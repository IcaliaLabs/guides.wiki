# Docker UCP Pro Tips

**[UPDATE]** Since UCP started using Swarm Mode instead of the Swarm "standalone" (some weeks after this was first written), re-configuring the Docker Engine to add labels is no longer necessary. Use:
  * Either `docker node update --label-add` or the UCP UI to add labels to nodes
  * `node.labels.[*your-label*] == [*your-value*]` constraint tags - even better under the `deploy.placement.constraints` key if your'e using Docker 1.13 along with `docker stack deploy --compose-file` command

# Swarm scheduling, constraints and Docker Compose

This was an embarrassing hard to find info... which was apparently right under our noses.

## Engine/Node labels

Some people over the forums are asking for this (including myself)... and although the documentation really contains most of the info needed (See [Compose / Swarm Manual Scheduling](https://docs.docker.com/compose/swarm/#/manual-scheduling)), the question is... HOW DO WE ADD LABELS TO A PARTICULAR ENGINE????

The documentation on how to add labels to an engine is clear *for cases where you run manually the docker engine* (which is zero percent of the cases)... but not so clear on which configuration file to edit... Turns out "it depends" on how the engine is installed...

### With Docker CS over a Debian host

When installed over a Debian host by following the install instructions, the engine is started up by `systemd`.

I figured out by looking at the `docker-machine` stuff that by default the systemd startup of the docker engine service is inherited from `/lib/systemd/system/docker.service`, but instead of editing that file directly, *you might want* to create & edit the file `/etc/systemd/system/docker.service` which will inherit from the former:

```
[Service]
ExecStart=/usr/bin/dockerd -H fd:// --label public-host=true --label app-host=true
```

(You can add more listeners and labels as you might see fit)

After that, you'll want to reload the systemd configuration (because we made changes) and restart the docker engine:

```
sudo systemctl daemon-reload && sudo systemctl restart docker
```

You can check the service status:

```
sudo systemctl status docker
```

If you have previously added this engine to the Docker UCP Swarm cluster, it might take some minutes for the label to appear on the control panel. But if you did this before joining the engine to the cluster, it will appear with the custom labels immediately.

## Deploying with Docker Compose

OK now that we've got the engines labeled the way we wanted, we can follow the docs regarding [Compose / Swarm Manual Scheduling](https://docs.docker.com/compose/swarm/#/manual-scheduling). Let's take a sample `docker-compose.yml` file:

```
version: "2"

services:
  nginx:
    image: nginx
    ports:
      - 80:80
    environment:
      constraint:public-host: =true # this is how it finally ended working for me with Docker UCP...
      constraint:app-host: =true
```

This way, we can ensure that the nginx container will run only on engines/nodes with public access (with a public IP) and with the HTTP port open.