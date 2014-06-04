# Preparations

    git clone https://github.com/freifunk-gluon/gluon.git
    
    cd gluonm/freifunk-gluon/gluon.wiki.git
    git submodule update --init

# Community specific settings

Community will store their configuration in their own repositories. To build a configuration, store it in `site/`.

    git clone https://github.com/freifunk-gluon/site-example.git site

# Building images

    make

Images will be stored in `images/ar71xx/...`