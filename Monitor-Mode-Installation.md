The three scripts mentioned in the following guide can be gotten from [files](https://github.com/Chunhai/csiTool). Note that you should at least check the interface number according to your own machine. For example, the 5300 interface on your laptop is wlan0 in most common case, but here it is set into wlan1 in setup_monitor_csi.sh and setup_monitor_csi_o.sh.

# Pre-installation on both laptops

Install necessary libraries.

    sudo apt-get install libcap-dev iw

Download and install LORCONv1. 

    sudo git clone https://github.com/dhalperi/lorcon-old.git
    cd lorcon-old
    make
    sudo make install

Compile injection 

    cd linux-80211n-csitool-supplementary/injection
    make
This step will generate random_packets script.

# Receiver side

    cd linux-80211n-csitool-supplementary/injection

Run the script.

    ./setup_monitor_csi.sh 64 HT20
or

    ./setup_monitor_csi_o.sh 64 HT20

Note that several results may occur after running the last script. 

1 If the process of that script hangs there, just try the other script. If it still remains the same, kill it and run it again and again until it can be executed.

2 Running the script may also gives you error like 'Device or resource busy'. If this happens, run `iwconfig` to check the network interface. If the interface mode is Monitor, frequency is 5.32GHZ and TX-Power is 15 dBm, then it should be fine. Otherwise, run `iw wlan0 set channel 64 HT20`  and check again, it should work now.

Above all, you should always check the results of `iwconfig`. The interface mode should be Monitor, frequency should be 5.32GHZ and TX-Power should be 15 dBm.

After the interface is successfully configured, you can log the csi data by

    sudo linux-80211n-csitool-supplementary/netlink/log_to_file csi.dat

# Transmitter side.

    cd linux-80211n-csitool-supplementary/injection

Run the script.

    ./setup_inject_csi.sh 64 HT20

Although it may give you error like the receiver side, it should work anyway. Just check the interface by `iwconfig`, it should show similar result like the following.
![Sample Result](https://github.com/Chunhai/csiTool/blob/master/IMG_2140.JPG)
Set the transmission rate.

    echo 0x4101 | sudo tee 'sudo find /sys -name monitor_tx_rate'

Send data.

    sudo ./random_packets 100000 100 1 10000

The first parameter represents the number of packets that are going to be sent, the second is the size of each packet, the third is the transmission mode, the last one is the transmission interval. The sampling rate can be calculated by 1000000/transmission interval.

You should be able to get csi data now.





