## How to compile the TF-modified FlightGear sources

    mkdir -p ~/flightgear/dnc-managed
    cd ~/flightgear
    git clone https://git.code.sf.net/p/flightgear/fgmeta
    cd ~/flightgear/dnc-managed
    ~/flightgear/fgmeta/download_and_compile.sh -j$(nproc) --override-repo FGFS=GitHub:github.com/ThunderFly-aerospace/FlightGear.git --component-branch FGFS=tf/gear_fix SIMGEAR FGFS DATA