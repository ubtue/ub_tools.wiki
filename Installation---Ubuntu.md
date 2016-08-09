    add-apt-repository ppa:ubuntu-lxc/lxd-stable # Needed to get a recent version of Go.
    apt-get update
    apt-get -y install clang golang wget
    apt-get -y install git apache2 mysql-server php5 php5-dev php-pear php5-json php5-ldap php5-mcrypt php5-mysql php5-xsl php5-intl php5-gd default-jdk 
    a2enmod rewrite
    php5enmod mcrypt
    /etc/init.d/apache2 restart

    # for ub_tools
    apt-get -y install libmagic-dev libpcre3-dev libssl-dev libkyotocabinet-dev mutt libxml2-dev libmariadbclient-dev libcurl4-openssl-dev ant libtokyocabinet-dev liblz4-tool libarchive-dev libboost-all-dev

MySQL muss über `mysql_secure_installation` konfiguriert werden.