# Application Workflow Overview

SpaceConverter can be used from Blender in two modes. In both, `space_converter` runs as a server next to the data, and the BSPACE add-on decides what to extract. They differ in where the volume is rendered:

- [Local Mode](Local-Mode): the extracted volume is sent to Blender on the user's PC and rendered there with EEVEE or Cycles.
- [Remote Mode](Remote-Mode): the extracted volume goes to the CyclesPhi render server on a cluster; only the rendered images reach the PC, where the [BRaaS-HPC RenderEngine add-on](https://github.com/It4innovations/braas-hpc-renderengine-addon) shows them in the viewport.

In remote mode the data stays on the clusters, so much larger volumes can be explored. In both modes each request is converted in memory and sent directly to its destination, without writing files on the cluster, which keeps the turnaround short.

For batch conversion without Blender (writing OpenVDB/NanoVDB files), see [How to Use SpaceConverter](How-to-Use-SpaceConverter).
