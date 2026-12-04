---
title: "Performance Analysis: Tools, Agents, and Challenges"
#
startdate: "2027-02-10"
#
time: "1:00pm - 2:30pm EST"
#
location: Online
#
type: Birds-of-a-Feather Session
series:
  - "CASS BoF Days"
#
venue: "2027 CASS BoF Days"
#
activities:
  - "STEP"
#
registration-url: https://www.zoomgov.com/meeting/register/5C9njtsKSdSalDbcbcZl5g
# Zoom host: David Bernholdt
#
presenters:
  - name: John Mellor-Crummey
    affiliation: Rice University
  - name: Jonathon Anderson
    affiliation: Rice University
#
organizers:
  - name: John Mellor-Crummey
    affiliation: Rice University
#
# artifacts:
#   - label: Slides
#     url: /assets/artifacts/cass-bof-days/
#     note: "(PDF)"
---
Does your application performance drop off at large scale? Are your GPUs idle more than you think? Do your kernels stall issuing memory accesses or waiting for them to complete? Do your kernels suffer from thread divergence in parts of your code?

In the first 65 minutes of the session, the session leaders will describe and demonstrate new capabilities in the HPCToolkit performance tools that help developers analyze GPU-accelerated applications at large scale. New and emerging capabilities include:

- Top-down analysis of GPU kernel performance on AMD, Intel, and NVIDIA GPUs that explains instruction-level performance including instruction issues, stalls, and stall reasons,

- A graphical user interface that now supports remote analysis of terabytes of traces from executions on tens of thousands of MPI ranks and GPUs to help you understand time-dependent behavior of your applications,

- Attribution of instruction-level performance in large kernels to helper functions, inlined code, loops, and deep calling contexts, providing insight that kernel-level metrics can't,

- A programmatic interface for extracting and analyzing performance data from HPCToolkit databases, and

- Using agents to analyze performance data collected by HPCToolkit.

The final 25 minutes of the session will be devoted to a discussion with attendees of their challenges analyzing the performance of their applications, shortcomings of tools, and a wish list for the future.
