Quick OCP command Cheat Sheet

oc help  // quick command list

oc login openshift_url:8443] // loging to your openshift instance

oc new-project <projectname>  // create  new oproject
oc status  // high level oveview of project

// deploy a docker image

oc new-app gitlab/gitlab-ce    // give your docker image
# oc get pods  // see deployed image

oc logs -p NAME  // see logs file of the image. enter the  name listed from above command output

#Common commands

systemctl restart atomic-master-openshift  // restart master
systemctl restart atomic-master-node       // restart node

journalctl -f -l -u atomic-openshift-master   // see recent logs of master
journalctl -f -l -u atomic-openshift-node     // see recent logs of node
journalctl -f -l -u docker oc get events      // see recent logs of docker

#login as local admin on master VM
oc login -u system:admin

# add admin role to project
oadm policy add-role-to-user admin juan -n your_project_name

# add cluster admin role to user
$ oadm policy add-cluster-role-to-user <role> <username>

LDAP group sync
Sync OpenShift groups with records from an external provider.

  # Sync all groups from an LDAP server
  oadm groups sync --sync-config=/path/to/ldap-sync-config.yaml --confirm

  # Sync all groups except the ones from the blacklist file from an LDAP server
  oadm groups sync --blacklist=/path/to/blacklist.txt --sync-config=/path/to/ldap-sync-config.yaml --confirm

  # Sync specific groups specified in a whitelist file with an LDAP server
  oadm groups sync --whitelist=/path/to/whitelist.txt --sync-config=/path/to/sync-config.yaml --confirm

  # Sync all OpenShift Groups that have been synced previously with an LDAP server
  oadm groups sync --type=openshift --sync-config=/path/to/ldap-sync-config.yaml --confirm

  # Sync specific OpenShift Groups if they have been synced previously with an LDAP server
  oadm groups sync groups/group1 groups/group2 groups/group3 --sync-config=/path/to/sync-config.yaml --confirm