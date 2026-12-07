# Mark Joseph Alfred Misheal

Second-year computer science student at Benha University, Faculty of Computers and
Artificial Intelligence (BFCAI), on a dual-degree computing BSc with Canterbury Christ
Church University. Expected to graduate in 2029. Based in Egypt.

Most of what I work on comes back to one question: can a cheap camera on an ordinary road
see a collision coming before it happens, on roads the standard datasets were never
collected from?

## Machine vision for Egyptian roads

**[road-risk-monitor](https://github.com/MarkJosephAlfred/road-risk-monitor)** is near-miss
detection on dashcam video: YOLOv8n detection, a Kalman-filter tracker, and a
calibration-free risk score built on apparent-size growth and corridor intrusion. On 108
labelled clips from a public Australian dashcam set it raises an alert on 64% of near
crashes and on 25% of normal drives, and runs at 39.6 frames per second on one CPU core at
320 px input. The README lists what did not work as well as what did. The
[note on Egyptian scenes](https://github.com/MarkJosephAlfred/road-risk-monitor/blob/main/docs/results-egyptian.md)
is the part to read.

**[egyptian-road-scene-dataset](https://github.com/MarkJosephAlfred/egyptian-road-scene-dataset)**
is 971 openly licensed photographs of Egyptian streets, with a per-image licence manifest
and 6,365 machine-generated vehicle boxes. It exists because the detector above had no
Egyptian data to be measured against. Run over all 971 images it gives mAP@50 of 0.529 at
640 px, and recall by reference box height running from 0.226 under 24 px to 0.765 above
192 px: the detector is weakest where the risk score needs a stable track. Fine-tuning on
three regions and testing on the held-out fourth changed nothing measurable, 0.397 against
0.395 zero-shot, and that null result is written up as one.

Both of those numbers measure agreement with a model-generated reference, not accuracy
against hand-drawn boxes. Both repositories say so, and say what would fix it.

## Two smaller projects

**[ai-lead-crew](https://github.com/MarkJosephAlfred/ai-lead-crew)** is three CrewAI agents
on Groq with Serper search that research a company and write a one-page lead report. One
report from a real run is in the repository, with its provenance.

**[ai-lead-research-agent](https://github.com/MarkJosephAlfred/ai-lead-research-agent)** is
an n8n workflow doing the same job without a chat window: a form, Gemini, and one row per
company in a Google Sheet. The first version wrote the whole report into three separate
columns. The repository keeps the screenshot of that broken sheet and the parser that fixed
it.

## Where this is going

I lead a six-person student team on an accident and traffic-blockage detection system for
traffic-camera video. It is still in design; road-risk-monitor is the part of that work
with measured results. I am applying to funded summer research placements for 2027 in
computer vision and intelligent transport.

## How I work

Small and checked beats large and asserted. Every number in these repositories comes with
the command that reproduces it, the limits sit next to the results, and off-the-shelf
components are named as off the shelf.

Parts of the code and the write-ups were produced with AI assistance. That is one reason
the repositories are built to be checked rather than taken on trust: run the script, read
the caveat, decide whether the number holds.
