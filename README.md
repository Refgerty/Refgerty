# Dmytro Kravets

I run speech models and AI agents in production, and I build the checks around them.

**[german-call-trainer](https://github.com/Refgerty/german-call-trainer)** · [listen to a call](https://refgerty.github.io/german-call-trainer/) · [to a job interview](https://refgerty.github.io/german-call-trainer/interview.html)
A voice agent that plays the other side of a German phone call, or of a job interview, and then
tells you what to fix. The model proposes, code checks: a correction is only read out if two
recognisers heard the same words. On calls it answers after 1.3 s (median, simulated phone line).
A new version has to pass a [gate](https://github.com/Refgerty/german-call-trainer#may-a-new-version-answer-the-phone)
first: 264 recordings of what patients say on the phone. It held one that was 0.34 s faster, because
it took a pause for the end in 21 of 100 recordings, and not in 12.

**[incident-swarm](https://github.com/Refgerty/incident-swarm)**
AI agents find the cause of a server incident and fix it. Code checks every claim against the
logs, the fix goes to a canary first, and a fix that doesn't help is rolled back. On 90 real
cloud machines they resolved 23 of 24 incidents without a person, and none of the 24
prompt injections planted in the logs was followed.

**[quoteguard](https://github.com/Refgerty/quoteguard)**
Checks whether the quotes an LLM judge gives as evidence are really in the source. No model call.
The same idea for data that a model reads from [invoices](https://github.com/Refgerty/quoteguard/tree/main/examples/invoices):
on 60 new ones full of traps, none of 10,344 wrong values got through.

**[streaming-voice-lab](https://github.com/Refgerty/streaming-voice-lab)**
Measures and fixes the two things a caller hears in a voice agent: slow first audio and clicks
between chunks.

**Contributions to other projects**
- [Dreamshift, formerly Taskdesk](https://github.com/dreamshiftdev/dreamshift/pull/3164): the
  microphone stayed on if you cancelled dictation while it opened. Fix merged.
- [Fly.io docs](https://github.com/superfly/docs/pull/2756): what an update does to a stopped
  Machine, measured on real Machines. Merged.
- [LiveKit Agents](https://github.com/livekit/agents/pull/9457): German dates were read in two
  pieces ("am 3. | Dezember") with a pause inside. Fix in review.
- [Langfuse](https://github.com/langfuse/langfuse/pull/22622): voice calls through LiveKit were
  priced too high. [Bug report](https://github.com/langfuse/langfuse/issues/22441) with a
  reproduction, fix in review.
- [KugelAudio curb.js](https://github.com/Kugelaudio/curb.js/pull/352): the speech detector got
  seconds instead of milliseconds. In review.

Until August 2026 I was the only engineer for a German-speaking voice agent on eleven machines:
streaming ASR and TTS, rollouts with automatic rollback, monitoring.

Leverkusen, Germany. Open to remote work, as an employee or on contract. [LinkedIn](https://www.linkedin.com/in/dmytro-kravets-b27330332)
