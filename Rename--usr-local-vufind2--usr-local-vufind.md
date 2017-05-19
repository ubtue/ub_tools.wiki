* pull in /usr/local/vufind2
* stop solr and apache
* ("umount /usr/local/vufind2/") "mv /usr/local/vufind2 /usr/local/vufind", (edit /etc/fstab,) ("mount /usr/local/vufind")
* empty cache dir, e.g. /usr/local/vufind/local/<ixtheo/relbib/krimdok>/cache
* edit the apache configs (vhosts + IxTheo/RelBib/KrimDok), fix the symlinks in /etc/httpd/conf.d/ if necessary
* edit crontab
* pull in ub_tools and make install
* edit and source /etc/profile.d/vufind.sh (make sure that no vufind2.sh exists anymore)
* edit /etc/systemd/system/multi-user.target.wants/vufind.service
* check/fix symlinks (e.g. use "find . -type l -ilname "\*vufind2\*" in dir + all subdirs
  * /var/lib/tuelib
  * /etc/httpd
  * (also check /usr/local/vufind for safety)
* grep vufind2 in /etc/selinux/targeted/contexts/files/file_contexts.local and use semanage to set the new policies and to delete the existing policies (use attached script)
* reboot the system

``````cat edit_selinux.sh 
#!/bin/bash
while IFS= read -r raw_line
do
    line="$(echo "$raw_line" |  tr -s ' ')"
    if [[ "${line:0:1}" == "#" || ${#line} == 0 ]]; then
        continue
    fi
    type=$(echo "$(echo $line | cut -d' ' -f2)" | cut -d: -f3)
    old_file_pattern=$(echo $line | cut -d' ' -f1)
    if [[ $old_file_pattern =~ /usr/local/vufind2 ]]; then
        new_file_pattern=$(echo "${old_file_pattern}" | sed s@/usr/local/vufind2@/usr/local/vufind@)
        semanage fcontext -a -t "${type}" "${new_file_pattern}"
        semanage fcontext -d "${old_file_pattern}"
    fi
done < /etc/selinux/targeted/contexts/files/file_contexts.local
``````
