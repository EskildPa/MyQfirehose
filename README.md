# MyQfirehose
How I got qfirehose on my Zyxel NR7101 with Openwrt

Got Openwrt SDK from
https://downloads.openwrt.org/releases/24.10.8/targets/ramips/mt7621/

Unpacked and renamed the folder 'sdk'

Unpacked qfirehose source to /home/eskild/qfirehose/tool-driver

Made feeds.conf in sdk folder

Made Makefile in /home/eskild/mypackages/utilities/qfirehose

Followed instructions from Openwrt Helloworld:

cd /home/eskild/sdk

./scripts/feeds update mypackages

./scripts/feeds install -a -p mypackages

make menuconfig //deselect all Global build settings, then M for Utilities,qfirehose. Then save

make package/qfirehose/compile

Output is in /home/eskild/sdk/bin/packages/mipsel_24kc/mypackages/qfirehose-1.5.1-r1.apk

Used scp to copy .apk file to NR7101

Installed on NR7101 with

apk add  --allow-untrusted qfirehose-1.5.1-r1.apk
