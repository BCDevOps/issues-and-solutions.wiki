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

## Storage Details

| Host             | Mount point                | Size | Tier | Purpose                                   |
|------------------|----------------------------|------|------|-------------------------------------------|
| ociopf-e-001.dmz | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e-001.dmz | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e-001.dmz | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e002.dmz  | /var/lib/etcd              | 50   | 3    | etcd storage                              |
| ociopf-e002.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e002.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e-001.dmz | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e002.dmz  | /var/lib/etcd              | 50   | 3    | etcd storage                              |
| ociopf-e003.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e003.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e003.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e003.dmz  | /var/lib/etcd              | 50   | 3    | etcd storage                              |
| ociopf-e005.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e005.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e005.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e005.dmz  | /registry                  | 300  | 3    | OpenShift Docker Registry                 |
| ociopf-e006.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e006.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e006.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e006.dmz  | /registry                  | 300  | 3    | OpenShift Docker Registry                 |
| ociopf-e007.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e007.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e007.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e008.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e008.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e008.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e009.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e009.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e009.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e010.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e010.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e010.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e011.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e011.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e011.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e012.dmz  | /var/lib/docker            | 300  | 3    | Docker container storage                  |
| ociopf-e012.dmz  | docker_vg (logical volume) | 300  | 3    | Docker image cache                        |
| ociopf-e012.dmz  | /var/log                   | 100  | 3    | System logs                               |
| ociopf-e013.dmz  | various                    | 1000 | 2    | Application / database persistent storage |


