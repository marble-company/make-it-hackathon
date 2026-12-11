# Make It Hackathon

**Marble’s computer-use track, Munich**

![Task Autocomplete for knowledge work](media/task-autocomplete.gif)

Computer-use models are getting better at working in the same software we use every day. At Marble, we think that will fundamentally change what it feels like to do knowledge work. A great coworker notices when there’s something they can take off your plate. You don’t have to stop, open a chat, and explain the job from scratch. What would it take for an agent to earn that same trust?

**Your challenge:** Build your own computer-use agent and explore what it feels like to work alongside it. It should live where people already work: on the desktop or in the browser. Use the sample traces as inspiration and design an experience that fits into someone’s day. The same nudge can be helpful before a task and distracting halfway through it. Show us how your agent knows when to help and when to stay quiet.

## What we use at Marble

At Marble, we build our desktop app with [Electron](https://www.electronjs.org/docs/latest) and use [Cua](https://cua.ai/docs) to let an agent work in the apps people already have open. The hackathon brief is more open: choose the interface that fits the person and the task. That might be a shortcut inside a browser tab, a voice cue while someone’s hands are busy, or something we haven’t thought of.

**Two examples to get you going:**
- **On the desktop:** [Our Cua + OpenAI Agents SDK starter](starter/openai_first_run.py) gives an agent three tools: see the screen, click, and ask the person for input. [Try the CLI](#try-the-cli) on a disposable desktop with fictional data.
- **In the browser:** [OpenAI’s computer-use example](https://github.com/openai/openai-agents-python/blob/main/examples/tools/computer_use.py) shows how to connect an agent to a browser using Playwright. Borrow the parts that help; the interface you build is up to you.

## Try the CLI

Two ways to run it. Install [uv](https://docs.astral.sh/uv/) first, then:

```sh
git clone https://github.com/marble-company/make-it-hackathon.git
cd make-it-hackathon
```

**1. The invoice desk in your browser** (needs Chrome):

```sh
uv run starter/first_run.py
```

It opens [the desk](app/index.html), reads a reply, and pauses before making a change. Press Enter to close. What happens next is yours to design.

**2. An agent on a disposable desktop** ([Cua + OpenAI Agents SDK starter](starter/openai_first_run.py)). You play the employee: the agent checks a synthetic purchase request on screen and asks you which queue to use and why.

1. Start Docker and pull the desktop image (**4.7 GB**, do it before the event):

   ```sh
   docker pull ghcr.io/trycua/linux@sha256:a54f40c5d5153d7d93b401081282d0aadc143bfb4352ea4efe65a3b135a0ae01
   ```

2. To watch the desktop live, install [Cua Spaces](https://cua.ai/download) once (no sign-in needed):

   ```sh
   curl -fsSL https://cua.ai/install.sh | sh -s -- --only spaces --no-onboarding
   ```

3. Set your OpenAI key and run:

   ```sh
   export OPENAI_API_KEY=sk-...
   uv run starter/openai_first_run.py --live --watch
   ```

4. A browser tab opens with the desktop (watch-only). Once you see the purchase desk, press **Enter** in the terminal.
5. Answer the agent's question in the terminal, with a reason, or press Enter to stop. Watch it click in the tab. It prints the receipt, for example `P-104 → Budget review`, and keeps the desktop open until you press **Enter** again.

Skip `--watch` (and step 2) to run without a viewer: the desktop then has no network at all. With `--watch` it gets a port on your machine only (127.0.0.1). Live mode sends the practice desktop’s screenshots and your answers to OpenAI, so use only fictional information.

## One example to get started: invoice follow-up

Two overdue invoices, two recorded decisions. For one, the employee drafts a reminder; for the other, she schedules a follow-up. If that sounds worth exploring, here’s a starting point. **You’re just as welcome to bring a different workflow.**

- Open [the invoice desk](app/index.html) locally in your browser. It works offline and never sends an email.
- Compare [the recordings and click traces](data/invoice-follow-up/) with [the workflow map](data/invoice-follow-up/workflow.json). Can you spot where the next click stops being obvious?
- With Chrome and uv installed, run `uv run starter/first_run.py`. It opens the desk, reads a reply, and pauses before making a change. What happens next is yours to design.

## Public datasets

| Dataset | Surface | What you'll find |
|---|---|---|
| [WONDERBREAD](https://huggingface.co/datasets/tkukurin/wonderbread) | SOP + browser use | Human demos with a written SOP, clicks, typing, screenshots and video |
| [GUIOpsBench](https://arxiv.org/abs/2611.38462) | SOP + browser use | Cloud-console SOPs paired with step-by-step screen runs |
| [SOP-Bench](https://huggingface.co/datasets/amazon/sop-bench) | SOP | Industrial SOP documents with tasks and expected outputs |
| [PSAI](https://huggingface.co/datasets/anaisleila/computer-use-data-psai) | Browser use + computer use | Human screen recordings with mouse and keyboard events |
| [A11y-CUA](https://huggingface.co/datasets/berkeley-hci/A11y-CUA) | Computer use + browser use | The same tasks done by people and by agents, with mouse and keyboard events |
