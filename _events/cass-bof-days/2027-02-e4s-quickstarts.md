---
title: "From Zero to Science in Minutes: Hands-On with E4S QuickStarts and Cache-Backed Images"
#
startdate: "2027-02-10"
#
time: "3:00pm - 4:30pm EST"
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
  - "PESO"
#
registration-url: https://us06web.zoom.us/meeting/register/K5DNopt3QA-hWngK7qOoow
# Zoom host: Mike Heroux
#
moderators:
  - name: Michael Heroux
    affiliation: ParaTools, Inc
#
organizers:
  - name: Michael Heroux
    affiliation: ParaTools, Inc
#
# artifacts:
#   - label: Slides
#     url: /assets/artifacts/cass-bof-days/
#     note: "(PDF)"
---
E4S is a curated ecosystem of HPC and AI libraries and tools for scientific computing, built on Spack and delivered as source, binary caches, and containers. For a stack of this scope, the first experience has historically been the hardest. Long builds, dependency conflicts, and system-specific configuration can take days before a user runs a single example. The E4S QuickStarts are designed to remove that barrier.

The QuickStarts (https://e4s.io/learn-quick-starts/) are short, practical walkthroughs that take a user from nothing to a working application. Current recipes cover:

1. A general E4S introduction. 2. AI frameworks and tools: PyTorch, TensorFlow, NeMo, BioNeMo, and vLLM. 3. Simulation and analysis tools: HYPRE, LAMMPS, and ParaView.

The key enabler is E4S cache-backed images (CBIs). A CBI pairs a lightweight container with a Spack binary cache. Users install exactly the packages they need, a la carte, in minutes rather than hours. They don't build from source, and they don't carry a monolithic image. In our experience, this changes what is practical. Simulation-informed AI training requires simulation codes and AI frameworks to coexist in one consistent, performant environment. CBIs make assembling that environment a routine step rather than a project. CBIs are also well suited to tutorials, training events, and other outreach activities, where every participant needs a working environment in the first few minutes.

This BOF has two halves. In the first, we present an overview of E4S, the QuickStart resources, and CBIs. In the second, we help attendees work through a QuickStart recipe of their choice, with E4S team members on hand. Attendees will leave with a working environment and a clear path to their next step.
