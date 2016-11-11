journalctl -f -l -u atomic-openshift-master
journalctl -f -l -u atomic-openshift-node
journalctl -f -l -u docker
oc get events
oc login -u system:admin
