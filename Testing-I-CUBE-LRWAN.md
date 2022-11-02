# I-CUBE-LRWAN 2.1.0 - doesn't work
First, we have tried the [I-CUBE-LRWAN version 2.1.0 software expansion package](https://www.st.com/en/embedded-software/i-cube-lrwan.html). We loaded the Ping Pong example project for the Nucleo L152RE board. STM32CubeIDE has built and flashed the project successfully, but it did not work out of the box.

It seems the shield does not work with the newer versions of the I-CUBE-LRWAN (>1.2.2) and the only available one is 2.1.0.

# Older versions of 
We have found the older versions of the I-CUBE-LRWAN software extension on STM's Japanese website. It does require an account to download (which even then does not work ~90% of the time) and the website is in Japanese only, so the 1.1.0 version of I-CUBE-LRWAN has been committed to the repository. 