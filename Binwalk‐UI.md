The [binwalk-ui](https://github.com/ReFirmLabs/binwalk/blob/master/scripts/binwalk-ui) bash script uses the [screen window manager](https://www.gnu.org/software/screen/manual/screen.html) to simultaneously display Binwalk's terminal output and log information in a split-screen window:

```
binwalk-ui -Me /tmp/firmware.bin
```
![image](https://github.com/user-attachments/assets/e3932978-8bdb-4e6c-bd29-a1b0c8d72d95)

This is especially useful when recursively extracting very large files which may take several minutes, or when debugging.

> [!NOTE]
> You must have the `screen` utility installed:
>
> ```
> sudo apt install screen
> ```

> [!TIP]
> The `binwalk-ui` script expects the Binwalk binary to be located at `./target/release/binwalk`.
> 
> If you have Binwalk installed elsewhere, set the `BINWALK_PATH` environment variable to the path where `binwalk` resides.

> [!TIP]
> The default `binwalk-ui` log level is `info`; you can override this by setting the [RUST_LOG](./Errors-and-Debugging) environment variable.