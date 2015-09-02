# Compiling Jython

Get jython from github...

    git clone https://github.com/jythontools/jython.git

I use the following script to compile jython...

    #!/bin/sh
    
    . ~/.bashrc
    
    # ant is not compatible with java-8
    # export JAVA_HOME=/usr/java/jdk1.8.0_05/
    export JAVA_HOME=/usr/lib/jvm/java-1.7.0-openjdk-1.7.0.51.x86_64
    export PATH=${JAVA_HOME}/bin:${PATH}

    git checkout v2.7.0

    ant clean

    #
    # Make sure all ant optional packages are installed...
    # yum install -y ant-antlr ant-apache-bcel ant-apache-bsf ant-apache-log4j \
    #                ant-apache-oro ant-apache-regexp ant-apache-resolver \
    #                ant-commons-logging ant-commons-net ant-contrib ant-javamail \
    #                ant-jdepend ant-jmf ant-jsch ant-junit ant-manual ant-nodeps \
    #                ant-scripts ant-swing ant-trax
    #

    cd maven
    ant bundle-all

The jython bundle will be in dist/. It will look like...

    jython-installer-2.7.0-SNAPSHOT-bundle.jar


