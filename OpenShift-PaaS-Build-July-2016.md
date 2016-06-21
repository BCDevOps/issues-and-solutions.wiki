## Infrastructure Layout

The embedded diagram represents our planned deployment layout.  The overall architecture is "OpenShift on top of a VMWare cluster on top of dedicated physical hardware".

![Layout](https://www.lucidchart.com/publicSegments/view/f58f68fb-7bec-43c4-bf4a-05f7498354b1/image.png)

## Host Details

Host Inventory 

| Internal Hostname | IP Address | Role                 | vCPUs | RAM  |
|-------------------|------------|----------------------|-------|------|
| ociopf-e-001.dmz  |            | Master #1            | 2     | 16GB |
| ociopf-e002.dmz   |            | Master #2            | 2     | 16GB |
| ociopf-e003.dmz   |            | Master #3            | 2     | 16GB |
| ociopf-e004.dmz   |            | Master Load Balancer | 2     | 16GB |
| ociopf-e005.dmz   |            | Infrastructure Node  | 2     | 16GB |
| ociopf-e006.dmz   |            | Infrastructure Node  | 2     | 16GB |
| ociopf-e007.dmz   |            | Node #1              | 2     | 64GB |
| ociopf-e008.dmz   |            | Node #2              | 2     | 64GB |
| ociopf-e009.dmz   |            | Node #3              | 2     | 64GB |
| ociopf-e010.dmz   |            | Node #4              | 2     | 64GB |
| ociopf-e011.dmz   |            | Node #5              | 2     | 64GB |
| ociopf-e012.dmz   |            | Node #6              | 2     | 64GB |
| ociopf-e013.dmz   |            | NFS Server           | 2     | 16GB |


