# Preparations

    git clone https://github.com/freifunk-gluon/gluon.git
    
    cd gluon
    git submodules init
    git submodules update

# Community specific settings

Community will store their configuration in their own repositories. To build a configuration, store it in `site/`.

    git clone https://github.com/freifunk-gluon/site-ffhl.git site

# Building images

    make

Images will be stored in `images/ar71xx/...`