Wanna track cats? 
[[https://github.com/namccart/201507_codesprint/blob/master/treadmillcats.mp4]]

Do this....

Build ffmpeg. I grabbed ffmpeg-2.7.2.tar.bz2.  Here's a config script... make sure to change your PREFIX (I'm installing it to the "user" directory in my standalone toolchain.
[[https://github.com/namccart/201507_codesprint/blob/master/my_config_ffmpeg.sh]]

Now get opencv with the application added and build using your ndk:

    git@tiny.ltsnet.net:namccar/opencv_android.git

    PKG_CONFIG_PATH=//home/namccart/android/android-toolchain/user/lib/pkgconfig \
    cmake -DCMAKE_TOOLCHAIN_FILE=~/android/lide/cmake/Toolchains/AndroidToolchain.cmake \
    -DANDROID_STANDALONE_TOOLCHAIN=/home/namccart/android/android-toolchain \
    -DWITH_OPENCL=ON -DBUILD_opencv_apps=1 \
    -DCODEC_DIR=/home/namccart/android/android-toolchain/user/lib ../

The application now depends on the codec .so's, so you'll have to move those to your device.

Enjoi tracking cats.

![cats tracked](https://github.com/namccart/201507_codesprint/blob/master/cats_tracked_14.png)