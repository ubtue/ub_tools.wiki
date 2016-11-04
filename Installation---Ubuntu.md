    add-apt-repository ppa:ubuntu-lxc/lxd-stable # Needed to get a recent version of Go.
    apt-get update
    apt-get -y install clang golang wget
    apt-get -y install git apache2 mysql-server php7.0 php7.0-dev php-pear php7.0-json php7.0-ldap php7.0-mcrypt php7.0-mysql php7.0-xsl php7.0-intl php7.0-gd openjdk-8-jdk
    a2enmod rewrite
    phpenmod mcrypt
    /etc/init.d/apache2 restart

    # for ub_tools
    apt-get -y install libmagic-dev libpcre3-dev libssl-dev libkyotocabinet-dev mutt libxml2-dev libmysqlclient-dev libcurl4-openssl-dev ant libtokyocabinet-dev liblz4-tool libarchive-dev libboost-all-dev

MySQL muss über `mysql_secure_installation` konfiguriert werden.