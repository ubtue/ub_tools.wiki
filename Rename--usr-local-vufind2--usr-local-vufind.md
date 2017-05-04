* pull in ub_tools and make install
* pull in /usr/local vufind2
* stop solr and apache and edit the apache configs for IxTheo and RelBib and fix the symlinks in /etc/httpd/conf.d/
* "umount /usr/local/vufind2/" "mv /usr/local/vufind2 /usr/local/vufind", edit /etc/fstab, "mount /usr/local/vufind"
* edit and source /etc/profile.d/vufind.sh
* grep vufind2 in /etc/selinux/targeted/contexts/files/file_contexts.local and use semanage to set the new policies and to delete the existing policies
* edit crontab
* edit /etc/systemd/system/multi-user.target.once/vufind.service
* fix symlinks in /var/lib/tuelib
* reboot the system
