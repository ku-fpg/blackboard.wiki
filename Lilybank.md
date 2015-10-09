
#### What i did 

    sudo mkdir local
    sudo mkdir andygill
    sudo chown andygill:andygill andygill
    sudo yum install emacs
    emacs boot.hs # make my HOME = /local/andygill

    sudo yum install haskell-platform  # install 7.8
    sudo dnf copr enable petersen/ghc-7.10.2
    sudo dnf install ghc cabal-install  --best --allowerasing
