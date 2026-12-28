# Agent switches mid-workflow — am I the only one getting amputated?

I'm a systems engineer with 40+ years in. These days I run real infrastructure with AI assistance every night — mail servers, Proxmox hosts, websites, the lot. I'm posting because my experience with ChatGPT has gone off a cliff, and I want to compare notes with anyone doing serious, multi-session technical work with these tools.

## The term I use for it: workflow amputation

You're hours into a workflow. The agent has the context built up — your machines, your decisions, the steps already verified. Everything is moving. **Then the agent switches.** The new one knows nothing. You re-explain, re-prove, re-paste — and half the time the work loops, regresses, or breaks outright. The thread gets cut and you start over from the stump. That's amputation, and it costs more than the task itself.

## A worked example, from tonight (IPs and names sanitized)

**The job:** add ONE public key to a server's root account. One line, in one file, on a machine I own.

**What I got from ChatGPT's newest, strongest coding model:**

First, a recital of my own context handed back to me — which machine I'm on, which workstation is offline — followed by a command for a *different* open task entirely (a container check from another thread). Thread bleed, before we even start.

Then the key command itself. Not `ssh root@[address]` and append the line. This:

> `read -r -p 'Dexter SSH IP: ' dexter_ip && printf '%s\n' '[assistant public key]' | ssh -o ConnectTimeout=8 -l root -- "$dexter_ip" 'IFS= read -r key && umask 077 && mkdir -p /root/.ssh && touch /root/.ssh/authorized_keys && chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys && { if grep -qxF -- "$key" ...; then echo "key already present"; else ... echo "key added"; fi; }'`

An interactive prompt for an address the model already knew. A paragraph of ceremony around a one-line append. Mid-task I had to stop and ask the model, in plain words: **"I'm just going to add that one key to the account. I mean, what is this for?"** When the operator has to ask the tool what the tool is doing, the tool has lost the plot.

And it contradicts itself as it goes. In this same session, the model first told me it needed information off my workstation to complete a task — then, a couple of pages later, breezily assured me the workstation "can stay offline." Both cannot be true. It noticed neither statement. Nobody is home keeping the story straight, because the agent holding the story keeps changing.

The command did run. It printed `key added`. And the model's verdict was: *"You're all set"* — success declared on an **append**, with the actual verification (can the key holder really log in?) left as homework for "the person on [the other server]."

**The verification was run that same evening — by my other agent.** It tested the connection in steps: jump host login, host key pinned, then the hop itself. Two early failures were on *its* side; it named the exact step that failed, fixed its own bookkeeping, and came back with the server's own hostname as proof. That's the difference I'm talking about. Not smarter. **Continuous.**

## The contrast, stated plainly

I've also been working with Muse — Meta's Muse — where you get **one agent**. The same agent every session, with persistent memory of my systems, my settled decisions, and my corrections. It doesn't get switched out mid-workflow. It remembers what we proved last week. When it fails, it can tell me which step failed, because it was *there* for the steps.

With ChatGPT, I used to get a good agent most of the time. Now I get about **one in ten**. And this isn't one bad night: I am on **day five** of trying to get broken links fixed on my own website in that ecosystem. Five days. For links.

To be fair: the key *did* land tonight. The model can do the task. It's everything around the task that has collapsed — the ceremony, the thread bleed, the context recitals, the self-contradictions, success declared without verification.

## My questions for this community

1. **Who is still using ChatGPT successfully for long, multi-session technical work — and how?**
2. **When you hit an agent switch, what's your workaround?** Pasting context back in? Keeping your own session logs? Projects, custom GPTs, memory features? Does any of it actually hold across a switch?
3. **What are your honest impressions of the newest model?** Better, worse, or just different from what you had six months ago?
4. **Who uses what for what?** ChatGPT, Muse, Gemini, local models — for coding, sysadmin work, writing, research. Where has each one actually earned its place in your workflow?

I'm not here to bury anybody. ChatGPT did good work with me when it worked, and I'd rather have a workaround than a eulogy. But if the switch problem has no workaround, that's worth saying out loud too — because a tool you have to re-teach every session isn't a tool, it's a recurring first day at a new job.

— William (BCBC)
