
#### What i did 

    sudo mkdir local
    sudo mkdir andygill
    sudo chown andygill:andygill andygill
    sudo yum install emacs
    emacs boot.hs # make my HOME = /local/andygill

We have emacs

    sudo dnf copr enable petersen/ghc-7.10.2
    sudo dnf install ghc cabal-install # install 7.10
    sudo yum install gcc  # needed for .h files?



####Useful to know

    sudo dnf remove cabal-install

