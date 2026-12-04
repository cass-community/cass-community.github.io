---
title: "E4S Beyond the Labs: Running DOE Scientific Software at University and NSF Centers"
#
startdate: "2027-02-11"
#
time: "1:00pm - 2:00pm EST"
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
  - "BSSwF"
#
registration-url: https://us06web.zoom.us/meeting/register/Ao6a3JWJShS2VwCd8g8G-w
# Zoom host: Colin Swanson
#
presenters:
  - name: Sameer Shende
    affiliation: University of Oregon
#
organizers:
  - name: Parmanand Sinha
    affiliation: University of Chicago
#
# artifacts:
#   - label: Slides
#     url: /assets/artifacts/cass-bof-days/
#     note: "(PDF)"
---
The Extreme-scale Scientific Software Stack (E4S) delivers DOE scientific software as Spack packages, binary caches, and container images. Many researchers who could use it work on university and NSF-funded clusters, where smaller support teams meet the same integration problems alone. Containers must run without root, jobs must bind the host MPI and GPU driver into the container at launch, and shared file systems enforce file-count quotas that large stacks reach quickly.

The MPI swap is where sites differ most. The organizer set up e4s-cl on a university cluster, an NSF ACCESS system, and a DOE GPU system, and each needed a different fix. With ptrace disabled, the profile had to be built by hand, and one missing MPI directory made srun hang. Where tracing worked, srun still crashed until a PMI library path pointed inside the container, and the MPI module's fabric settings leaked into containers. The PBS system needed Cray MPICH's ABI library tree and its launcher's paths. On the two Slurm systems, the fixed setup matched native MPI latency (about 1.5 microseconds), against 12 to 32 microseconds for the container's own MPI.

This BoF brings together facility staff, researchers, research software engineers, and E4S and Spack developers to compare what works outside DOE facilities, around four questions: (i) container policy, including rootless runtimes and user namespaces; (ii) near-native interconnect and GPU performance from containers, including site e4s-cl MPI profiles; (iii) the storage cost of large stacks; and (iv) when to extend an E4S base image (e.g., with e4s-alc) instead of building from scratch.

Lightning talks from the E4S team and the organizer open the session, followed by moderated discussion. A shared table of site profiles, extended by attendees, will be posted openly afterward.
