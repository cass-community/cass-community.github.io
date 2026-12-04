---
title: "Solving Large Sparse Linear Systems with SuperLU_DIST and STRUMPACK: New Features and Best Practices"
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
  - "CORSA"
  - "FASTMath"
  - "CASS"
#
registration-url: https://us06web.zoom.us/meeting/register/pUb5-nlwSGCzVUZ45ak-UQ
# Zoom host: Colin Swanson
#
presenters:
  - name: Yang Liu
    affiliation: Lawrence Berkeley National Laboratory
  - name: Tianyi Shi
    affiliation: Lawrence Berkeley National Laboratory
  - name: Xiaoye Li
    affiliation: Lawrence Berkeley National Laboratory
#
panelists:
  - name: Yang Liu
    affiliation: Lawrence Berkeley National Laboratory
  - name: Tianyi Shi
    affiliation: Lawrence Berkeley National Laboratory
  - name: Xiaoye Li
    affiliation: Lawrence Berkeley National Laboratory
#
moderators:
  - name: Yang Liu
    affiliation: Lawrence Berkeley National Laboratory
#
organizers:
  - name: Yang Liu
    affiliation: Lawrence Berkeley National Laboratory
  - name: Tianyi Shi
    affiliation: Lawrence Berkeley National Laboratory
  - name: Xiaoye Li
    affiliation: Lawrence Berkeley National Laboratory
#
# artifacts:
#   - label: Slides
#     url: /assets/artifacts/cass-bof-days/
#     note: "(PDF)"
---
SuperLU_DIST and STRUMPACK are software packages developed at LBNL that provide direct solvers and rank-structured preconditioners for large sparse linear systems. Based on supernodal and multifrontal methods, respectively, they support efficient distributed-memory parallelism on CPUs and GPUs. Both packages have been widely adopted in scientific and engineering applications across government laboratories, industry, academia, and research institutes. However, many recent features remain unfamiliar to the broader user community.

This birds-of-a-feather (BOF) session will provide a high-level overview of recent advances in both packages, including (1) SuperLU_DIST: batched and GPU-resident interfaces, Python interoperability, mixed-precision capabilities, and support for symmetric LDLT factorization; and (2) STRUMPACK: new compression algorithms, including CPU and GPU implementations of H2 methods, deterministic butterfly algorithms, and GPU-accelerated HODLR methods. The session will highlight the capabilities and practical use of these features and invite audience discussion on potential collaborations and priorities for future development.
