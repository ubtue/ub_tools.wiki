* pull in /usr/local vufind2
* stop solr and apache
* ("umount /usr/local/vufind2/") "mv /usr/local/vufind2 /usr/local/vufind", (edit /etc/fstab,) ("mount /usr/local/vufind")
* empty cache dir, e.g. /usr/local/vufind/local/<ixtheo/relbib/krimdok>/cache
* edit the apache configs (vhosts + IxTheo/RelBib/KrimDok), fix the symlinks in /etc/httpd/conf.d/ if necessary
* edit crontab
* pull in ub_tools and make install
* edit and source /etc/profile.d/vufind.sh (make sure that no vufind2.sh exists anymore)
* edit /etc/systemd/system/multi-user.target.wants/vufind.service
* (check/fix symlinks in /var/lib/tuelib)
* grep vufind2 in /etc/selinux/targeted/contexts/files/file_contexts.local and use semanage to set the new policies and to delete the existing policies
* reboot the system
