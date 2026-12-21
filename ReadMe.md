<img src="./vizag.svg" width="100%" alt="Maruthi Charan — Software development and data science. A lighthouse on the Vizag coast at dusk.">

**నమస్కారం! I’m Maruthi.** I switch between Telugu and English every day, so I built [Orbit](https://github.com/maruthi-charan/orbit) to work in both. I’m looking for an entry-level role in software development or data.

[LinkedIn](https://www.linkedin.com/in/maruthi-charan-veluvarthi-141b622b4) &nbsp; · &nbsp; [All repositories](https://github.com/maruthi-charan?tab=repositories) &nbsp; · &nbsp; [Banner SVG](https://github.com/maruthi-charan/maruthi-charan/blob/main/vizag.svg)

## Try my work

### [Orbit](https://github.com/maruthi-charan/orbit) &nbsp; · &nbsp; JavaScript

Attach a text file and type `వెతుకు: ఉద్యోగం` or `find: ఉద్యోగం`. Both commands return matching lines with their line numbers. Search runs in your browser without an API key.

[Run Orbit locally](https://github.com/maruthi-charan/orbit#run-locally) &nbsp; · &nbsp; [More Telugu commands](https://github.com/maruthi-charan/orbit#telugu-commands)

### [CIN & LLPIN Checker](https://github.com/maruthi-charan/filesure-cin-checker) &nbsp; · &nbsp; JavaScript

Check the format of Indian company and LLP identifiers in bulk. [Open the demo](https://cin-checker-maruthi.bravestoat16384.chatgpt.site/), choose **Try sample data**, then **Check identifiers**. Can you spot the one invalid entry?

<details>
<summary>See the answer</summary>

The fourth entry uses `ZZ` as its state code. The checker flags that field and keeps the original line number so you can fix the source file. A valid format alone doesn’t prove that a company is registered.

[Read the validation tests](https://github.com/maruthi-charan/filesure-cin-checker/blob/main/checker.test.js)

</details>

### [HTTP Log Triage](https://github.com/maruthi-charan/http-log-triage) &nbsp; · &nbsp; Python

Two servers log errors at `09:01:03 +0530` and `03:31:30 +0000` on the same day. How far apart are they?

<details>
<summary>Reveal the time difference</summary>

**27 seconds.** The first timestamp is 03:31:03 UTC. Converting both to UTC puts the 502 and 503 in the same minute. My command-line tool groups these errors and exports a report without IP addresses or request paths.

[Sample log](https://github.com/maruthi-charan/http-log-triage/blob/main/sample.log) &nbsp; → &nbsp; [Generated report](https://github.com/maruthi-charan/http-log-triage/blob/main/example-report.md)

</details>

## Computer vision

For my B.Tech in CSE (Data Science), I worked on **pancreas segmentation**. The goal was to label individual pixels in CT images. Explore the [notebook](https://github.com/maruthi-charan/PANCREATIC/blob/main/pancrease-ct.ipynb) or compare a [CT slice](https://github.com/maruthi-charan/PANCREATIC/blob/main/img_00000.png) with its [mask](https://github.com/maruthi-charan/PANCREATIC/blob/main/mask_00000.png).
