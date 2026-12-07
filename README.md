# Mark Joseph Alfred Misheal

Second-year computer science student at Benha University (Faculty of Computers and AI),
working on computer vision for road safety. Based in Egypt.

Most of my work is about one question: can a cheap camera on an ordinary road see an
accident coming before it happens?

## What I am working on

**[road-risk-monitor](https://github.com/MarkJosephAlfred/road-risk-monitor)** - near-miss
detection on dashcam video. YOLOv8n for detection, a Kalman-filter tracker and a
calibration-free risk score on top. Evaluated on 108 labelled clips from a public dashcam
set: it catches 64% of near misses with a false alert on one normal clip in four, and runs
at 39 frames per second at 320 px input on a single CPU core. The README states what failed as well as what
worked.

**[ai-lead-crew](https://github.com/MarkJosephAlfred/ai-lead-crew)** - a multi-agent system
that researches a company and writes a lead report, built with CrewAI, Groq and Serper.

## How I work

I would rather ship something small that I can defend line by line than something large I
cannot explain. That means measuring instead of estimating, writing down what did not work,
and saying plainly when a component is off-the-shelf rather than mine.
