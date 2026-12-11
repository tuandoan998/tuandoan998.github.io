---
title: "Auto Start, Use and Stop RunPod GPU Pods from the Terminal"
date: 2026-12-11
permalink: /posts/2026/12/runpod-automation/
tags:
  - RunPod
  - GPU
  - DevOps
  - Bash
  - Claude Code
  - Automation
excerpt: "One command gets a GPU, wires up SSH and clones the repo. One command stops it. A watchdog makes sure a forgotten pod never bills all night, and an optional loop lets Claude Code work on the pod unattended."
---

My laptop has no GPU. My side project, a computer-vision pipeline, needs one for model tests, and it needs one for only a few hours at a time. [RunPod](https://runpod.io?ref=jafcu63p) rents GPUs by the hour, so the plan was simple: start a pod, do the GPU work, stop the pod.

Doing that by hand gets old fast. You pick a GPU in the console and find it out of stock. You try another one. You copy the IP and port into `~/.ssh/config`. You install git, uv, node and Claude Code. You clone the repo, which is private, so the pod needs credentials. Then you forget to stop it and pay for a night of idle A5000.

So I wrote a few Bash scripts. The whole flow is now:

```bash
infra/runpod/gpu_up.sh      # get a GPU, write the SSH alias, set up the pod
ssh myproject-gpu           # work (or VS Code → Remote-SSH)
infra/runpod/gpu_down.sh    # stop it
```

They have run all my GPU work for the past week, including several unattended overnight runs. The code is on GitHub: **[tuandoan998/runpod-agent-loop](https://github.com/tuandoan998/runpod-agent-loop)**. It's about 1,100 lines with comments, so this post shows only the parts that matter and what each one taught me.

---

## What is RunPod?

[RunPod](https://runpod.io?ref=jafcu63p) is a GPU cloud. You rent a GPU by the hour, with no contract and no minimum, and you stop paying for compute when you stop the machine. It is popular with ML engineers and hobbyists because consumer and workstation cards that the big clouds don't offer, like the RTX 3090, 4090 and A5000, cost a fraction of an A100 hour.

The unit you rent is a **pod**: a Docker container with one or more GPUs attached. You choose the image, for example `runpod/pytorch` with CUDA and PyTorch already installed, and get SSH, a web terminal or Jupyter into it. A few ideas matter for the rest of this post:

- **Two clouds.** *Secure Cloud* runs in data centers RunPod works with. *Community Cloud* runs on machines from vetted individual hosts. It is often cheaper, but those are third-party machines, and capacity there is less predictable.
- **Two kinds of disk.** The *container disk* holds the OS and anything you install. It is wiped every time the pod stops. The *volume*, mounted at `/workspace`, survives a stop. Put your code, caches and model weights there. *Network volumes* (Secure Cloud) can even outlive the pod and move between pods.
- **Stop vs terminate.** *Stop* releases the GPU: compute billing ends, and you pay a small storage fee for the volume. *Terminate* deletes the pod and its volume.
- **Stock changes by the minute.** A GPU type that was free an hour ago may have none available now.
- **An API.** Everything in the console is also available through a GraphQL API and the `runpodctl` CLI. That is what makes the automation below possible.

RunPod also sells *Serverless* GPU endpoints that scale to zero, but this post only uses pods.

Prices on the day I wrote this, one GPU, on-demand:

| GPU | VRAM | Secure Cloud | Community Cloud |
|---|---|---|---|
| RTX 3090 | 24 GB | – | $0.22/h |
| RTX A5000 | 24 GB | $0.27/h | – |
| RTX 4000 Ada | 20 GB | $0.28/h | – |
| A40 | 48 GB | $0.59/h | – |

At these rates the GPU itself is cheap. The expensive part is a pod you forgot about, which is the main thing these scripts prevent.

*If you want to try it, [this is my referral link](https://runpod.io?ref=jafcu63p). Sign up through it and add your first $10, and RunPod gives you a one-time credit of $5 to $500. I get a small credit too, and it costs you nothing.*

---

## The shape of it

![Laptop scripts drive the RunPod API and the pod. The pod clones from GitHub, pushes branches, reports to your phone and stops itself.](/assets/images/runpod/overview.svg)

Two config files drive everything:

- `infra/project.env` is committed and holds no secrets: repo URL, GPU list, disk sizes, SSH alias, limits.
- `~/.config/infra/secrets.env` stays on the laptop, mode 600: the RunPod API key, the Claude token, and optionally a Hugging Face token and an ntfy topic.

You copy the `infra/` folder into any repo, edit `project.env`, and it works.

## 1. Talking to RunPod: one `gql` function

RunPod has a GraphQL API at `https://api.runpod.io/graphql`. Every laptop script goes through one helper:

```bash
gql() {
  local resp code
  # The key goes in on stdin (-H @-), not in argv, so it never shows up in `ps`.
  resp="$(printf 'Authorization: Bearer %s\n' "$RUNPOD_API_KEY" \
    | curl -sS -w '\n%{http_code}' -H @- -H 'Content-Type: application/json' \
        -d "$(jq -n --arg q "$1" '{query: $q}')" https://api.runpod.io/graphql)" || return 1
  code="${resp##*$'\n'}"; resp="${resp%$'\n'*}"
  case "$code" in 401|403) echo "RUNPOD_API_KEY was rejected (HTTP $code)" >&2; return 1 ;; esac
  # A 401 body like {"error":{}} is valid JSON too, so require a real GraphQL reply.
  jq -e 'has("data") or has("errors")' >/dev/null <<<"$resp" || return 1
  printf '%s\n' "$resp"
}
```

**Lesson:** the first version only checked that the reply parsed as JSON. My old key had expired, RunPod answered `401` with the body `{"error":{}}`, and the script carried on as if nothing was wrong. It deployed nothing and said nothing. Now it checks the HTTP status, needs a `data` or `errors` key, and `gpu_up.sh` runs a cheap `query { myself { id } }` before it tries to deploy.

## 2. Getting a GPU, whatever is in stock

GPU stock on RunPod changes by the minute. Asking for one exact GPU fails often, so `gpu_up.sh` walks a list of acceptable GPUs, first on Secure Cloud and then on Community Cloud:

```bash
IFS=',' read -r -a GPUS <<<"$GPU_CANDIDATES"   # "NVIDIA RTX A5000,NVIDIA GeForce RTX 3090,..."
for cloud in $CLOUD_ORDER; do                   # "SECURE COMMUNITY"
  for gpu in "${GPUS[@]}"; do
    id="$(deploy "$cloud" "$gpu")"              # podFindAndDeployOnDemand
    [ -n "$id" ] || continue
    save_state "POD_ID=$id" ...                 # so gpu_down.sh works even if we fail below
    ipport="$(wait_for_ssh_port "$id")"
    [ -n "$ipport" ] && break 2
    gql "mutation { podTerminate(input: {podId: \"$id\"}) }"   # no public SSH port: next one
  done
done
```

`deploy` is one `podFindAndDeployOnDemand` mutation. Two of its fields matter more than they look:

```graphql
supportPublicIp: true, startSsh: true, ports: "22/tcp",
volumeInGb: 30, volumeMountPath: "/workspace"
```

**Lessons:**

- Without `supportPublicIp` and `startSsh`, Community pods often come up with **no public SSH port** at all. Even with them it still happens sometimes, which is why the loop terminates a pod that never gets a port and moves on.
- GPU ids must be RunPod's exact ids. `NVIDIA RTX PRO 4000` doesn't exist; it's `NVIDIA RTX PRO 4000 Blackwell`. A wrong id fails quietly forever. `gpu_list.sh` lists what's in stock now, cheapest first, and warns about ids in your list that RunPod doesn't know. The `gpuTypes` query is public, so it needs no API key:

```bash
$ infra/runpod/gpu_list.sh
   GPU id (for GPU_CANDIDATES)     VRAM    SECURE          COMMUNITY
   NVIDIA GeForce RTX 4070 Ti      12 GB   -               Low $0.19/h
*  NVIDIA GeForce RTX 3090         24 GB   -               Low $0.22/h
*  NVIDIA RTX A5000                24 GB   Low $0.27/h     -
*  NVIDIA RTX 4000 Ada Generation  20 GB   Low $0.28/h     -
   NVIDIA RTX PRO 4000 Blackwell   24 GB   Medium $0.57/h  -
   ...
```

- Check that your framework supports the GPU before you add it. My pinned torch build had no kernels for Blackwell cards (`sm_120`), so they are out of my list.
- Once a pod exists it bills, so `gpu_up.sh` has an `EXIT` trap. If anything fails after creation, it tells you, loudly and by phone, that the pod is still running.

## 3. Waiting for SSH and writing the config

`wait_for_ssh_port` polls the pod every 10 seconds until a public port maps to 22:

```bash
jq -r '.data.pod.runtime.ports[]? | select(.privatePort == 22 and .isIpPublic == true)
       | "\(.ip) \(.publicPort)"'
```

Then it writes one file per pod into `~/.ssh/config.d/` (and adds `Include config.d/*` to the top of `~/.ssh/config` once):

```
Host myproject-gpu
  HostName 213.173.x.x
  Port 40123
  User root
  IdentityFile ~/.ssh/id_ed25519
  StrictHostKeyChecking accept-new
  UserKnownHostsFile ~/.ssh/known_hosts.d/runpod-myproject-gpu
```

Every new or resumed pod gets a new host key, so each pod has its own `known_hosts` file. The script deletes it before each new pod, accepts the first key, then pins it. A stale IP:port that later belongs to someone else's pod is refused instead of trusted. After this, `ssh myproject-gpu` and VS Code Remote-SSH just work.

## 4. Setting up the pod: idempotent bootstrap

`setup_pod` sends three things to `~/.infra/` on the pod with `umask 077`, over SSH stdin, so no secret ever sits in a command line:

1. `env`: the project config plus the tokens.
2. `stop_pod.sh`: so the pod can stop itself (see the next section).
3. `deploy_key`: a GitHub deploy key with write access to this one repo.

Then it pipes `bootstrap.sh` into `ssh myproject-gpu 'bash -s'`. The bootstrap installs whatever is missing (git, jq, tmux, uv, Node, Claude Code), clones or fetches the repo, and runs the project's `./init.sh`. Every step checks first and skips work already done, so it is safe to run again. That matters because **stopping a RunPod pod wipes everything outside `/workspace`**. Your clone survives, but your tools, keys and `~/.bashrc` don't. So resuming a pod runs the full setup again:

```bash
infra/runpod/gpu_status.sh --start   # podResume → wait for SSH → rewrite alias → setup_pod
```

Why a deploy key and not a personal token? A deploy key can push to one repo and has **no API access**. The pod can push branches, but it can't open, approve or merge a PR. A `pre-push` hook on the pod also refuses pushes to `main`, and server-side branch protection (`protect_branch.sh`) is the real guard where your GitHub plan has it.

Two smaller fixes from real runs:

- `HF_HOME=/workspace/.cache/hf` keeps model weights on the volume, so they survive a stop and stay off the small container disk.
- `HF_HUB_DISABLE_XET=1`: Hugging Face's Xet download backend stalled on the pod. Plain HTTP works.

## 5. Auto stop: three layers so a pod never runs all night

First, the states a pod goes through with these scripts:

![Pod lifecycle: deploying, waiting for SSH, setting up, running, stopped, terminated, with the retry, resume and failure paths](/assets/images/runpod/pod-lifecycle.svg)

This is the part that saves money. A pod can stop itself because RunPod puts a **pod-scoped API key** and the pod id into the container's environment. `stop_pod.sh` uses them:

```bash
# SSH and tmux shells may not inherit RunPod's env vars, so read them from PID 1.
for var in RUNPOD_POD_ID RUNPOD_API_KEY; do
  if [ -z "${!var:-}" ] && [ -r /proc/1/environ ]; then
    val="$(tr '\0' '\n' </proc/1/environ | sed -n "s/^${var}=//p" | head -1)"
    [ -n "$val" ] && export "$var=$val"
  fi
done

say "⏹ pod ${RUNPOD_POD_ID} stopping (${reason})"     # echo + ntfy push to the phone
# runpodctl's syntax changed across versions: try the new form, the old one, then the API.
runpodctl pod stop "$RUNPOD_POD_ID" 2>/dev/null || runpodctl stop pod "$RUNPOD_POD_ID" 2>/dev/null && exit 0
printf 'Authorization: Bearer %s\n' "$RUNPOD_API_KEY" | curl -sS -H @- -H 'Content-Type: application/json' \
  -d "{\"query\":\"mutation { podStop(input: {podId: \\\"$RUNPOD_POD_ID\\\"}) { id desiredStatus } }\"}" \
  https://api.runpod.io/graphql | grep -q desiredStatus && exit 0
say "⚠ pod ${RUNPOD_POD_ID} could NOT stop itself — stop it in the RunPod console"
```

The three layers that call it:

1. **Watchdog.** The very first thing `bootstrap.sh` does, before anything that could fail, is start a background `sleep $((WATCHDOG_HOURS * 3600)); stop_pod.sh watchdog`. It runs the copy in `~/.infra`, so it works even if the clone fails. Whatever happens after that, the pod is gone in 10 hours.
   ```bash
   nohup bash -c "sleep $(( WATCHDOG_HOURS * 3600 )); bash \$HOME/.infra/stop_pod.sh watchdog" infra-watchdog &
   ```
   The last argument, `infra-watchdog`, becomes `$0` of that shell, so `pgrep -f infra-watchdog` finds it and a second bootstrap never starts two.
2. **End of a job.** The unattended loop calls `stop_pod.sh` when it finishes, and from an `EXIT` trap when it crashes.
3. **From the laptop.** `gpu_down.sh` sends `podStop` (GPU released, `/workspace` kept for a small storage fee) or `--terminate` (pod and volume deleted).

`gpu_down.sh` first SSHes in and **refuses to stop the pod if work would be lost**:

```bash
ssh "$SSH_ALIAS" "cd '$REPO_DIR' && { git status --porcelain; \
  git log --oneline --branches --not --remotes; git stash list; } | head -10"
```

That catches uncommitted changes, commits that no remote has (on any branch), and stashes. If the pod can't be reached, a plain stop still goes ahead, because the volume survives. `--terminate` refuses, because it deletes the volume. `--force` skips both checks.

**Lesson:** a stopped pod on **Community Cloud may never come back**. Resuming needs a free GPU on that same machine, and I got "This machine does not have the resources". Then you can't reach the pod to check for unpushed work, so the only way out is `--terminate --force`, and anything not pushed is lost. Either push often or stay on Secure Cloud. The unattended loop pushes after every session for this reason.

## 6. Using the pod: by hand or unattended

**By hand** is just SSH. `ssh myproject-gpu`, `cd /workspace/myproject`, run your GPU tests or `claude`, `git push` (the deploy key works), then `gpu_down.sh`.

**Unattended** is `gpu_up.sh --loop`. After setup it starts `agent_loop.sh` in a tmux session on the pod. The loop runs Claude Code headless, one fresh session per feature:

```bash
timeout "$budget" claude -p "$(prompt_for "$fid" "$fname")" --output-format json \
  --model sonnet --max-turns 200 --dangerously-skip-permissions >"$logf" 2>&1
```

![One iteration of the agent loop: pick a feature, run a Claude session, sleep on a usage limit, auto-commit, review, verify and push, or wrap up](/assets/images/runpod/agent-loop.svg)

After each session the runner, not the model:

1. Commits anything the session left uncommitted, except files over 5 MB (renders, weights).
2. Reviews the new commits: a change to a protected path (`CLAUDE.md`, the test runner, `infra/`) ends the run with ⚠. So does editing a feature's definition, or marking a "needs human review" feature as passing.
3. Runs the quick test suite.
4. Pushes the run's branch, `agent/run-YYYYMMDD-HHMM`.

When it ends, because the features ran out, it hit the time budget or there were two sessions in a row with no progress, it sends the summary to my phone through [ntfy](https://ntfy.sh) and stops the pod. In the morning I open a draft PR from the laptop (the summary prints the `gh pr create` command), review it, and merge it.

It needs `--dangerously-skip-permissions` because nobody is there to approve prompts. That is acceptable only because the pod is the sandbox: a disposable container, a push-only key for one repo, and a branch I review before anything reaches `main`. Pods run as root, and Claude Code refuses to skip permissions as root unless `IS_SANDBOX=1` is set, so the loop sets it.

**Usage limits.** On a Claude Pro plan, a long run will hit the 5-hour limit. `loop_checks.py limit` reads the JSON result, parses the reset time ("resets 3am (Asia/Ho_Chi_Minh)" or an older `|<unix time>` form), sleeps until then plus two minutes, and retries the same feature. A weekly limit ends the run, since waiting won't help. The pod bills while it sleeps, about $0.27 for an hour on an A5000. Expect 2–4 features per run on Pro, not 20.

The loop only works because my repo has an agent harness: a feature list, a script that refuses to mark a feature passing without recorded evidence, and a verify script. Without a harness, use the scripts for hands-on GPU work only. `gpu_up.sh`, `gpu_down.sh` and `bootstrap.sh` don't need it.

## 7. Small things that each cost me an evening

- **Time zones on minimal images.** `TZ=Asia/Ho_Chi_Minh` silently falls back to UTC when the image has no tzdata. The POSIX form `TZ=ICT-7` (the sign is inverted: `-7` means GMT+7) needs no tzdata. Branch names, logs and reset times all depend on it.
- **Disk quota.** Once the caches live on `/workspace`, the volume fills up instead: a 15 GB uv cache plus model weights hit the quota, and one model-cache fill died at 24 of 60 photos with `Disk quota exceeded`. Size `VOLUME_GB` for your caches (I moved from 30 to 60 GB).
- **`gh pr create --fill`** needs the head branch checked out locally. From the laptop, build the body with `git log origin/main..origin/<branch>` instead.
- **Prebuilt image.** `docker/Dockerfile` bakes the tools into RunPod's PyTorch image. Boot drops from minutes to seconds. It's optional; the bootstrap installs everything anyway.

## Cost in practice

| What | Cost |
|---|---|
| RTX A5000, Secure Cloud | ≈ $0.27/h while running |
| Stopped pod | Storage only (the `/workspace` volume) |
| A forgotten pod | At most `WATCHDOG_HOURS` × hourly price, then it stops itself |

The watchdog is the line that matters. Everything else is convenience.

## Try it

```bash
git clone https://github.com/tuandoan998/runpod-agent-loop
cp -r runpod-agent-loop/infra your-repo/
cp your-repo/infra/project.env.example your-repo/infra/project.env   # then edit it
```

Then follow the one-time setup in the [README](https://github.com/tuandoan998/runpod-agent-loop#one-time-setup): RunPod API key, SSH key, deploy key, secrets file. After that, the GPU is one command away and stops itself.
