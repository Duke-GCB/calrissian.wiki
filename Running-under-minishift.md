Minishift can be use to run calrissian locally for small workflows.
This is meant to be used for development/testing as this is not a good way to run large scale workflows.

## Installing Minishift
https://docs.okd.io/latest/minishift/getting-started/installing.html

## Starting Minishift
Start minishift with a larger memory and cpu values than the default.
For example:
```
minishift start --memory 16GB --cpus 8
```

## Changes to calrissian Openshift templates
When running minishift images built by [openshift/BuildConfig.yaml](https://github.com/Duke-GCB/calrissian/blob/master/openshift/BuildConfig.yaml) are not available at `docker-registry.default.svc`.
Instead once the BuildConfig has been completed go into your minishift web console and look in the `Image Streams` section for the `Docker Repo` for the `carissian` image. For me this value is always `172.30.1.1:5000/calrissian/calrissian`.
You will need to change the following line in all the Openshift Job templates(StageInputDataJob.yaml, etc):
```
    image: docker-registry.default.svc:5000/calrissian/calrissian:latest
```
Change it to something like this:
```
    image: 172.30.1.1:5000/calrissian/calrissian:latest
```
Be sure to maintain the same level of indenting.


## Persistent volumes
Minishift comes with 100 persistent volumes that do not recycle (at least in my case).
Once these have been exhausted new persistent volume claims will be stuck in Pending state forever.
Switching to the `system:admin` user where you can manually recycle these:
```
oc login -u system:admin
```
List your persistent volumes:
```
oc get pv
```
For those that are not currently `Bound` you can mark them as available again "recycle" them via:
```
oc patch pv/pv0100 --type json -p $'- op: remove\n  path: /spec/claimRef'
```
Unfortunately the volumes still contain their previous contents.

These steps are patterned after:
https://dentrassi.de/2017/11/27/manually-reclaim-persistent-volume-in-openshift/

