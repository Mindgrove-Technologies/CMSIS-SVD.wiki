Welcome to the CMSIS-SVD wiki!

1. Clone this repository, and install.
2. Pass the below command from the `secure-iot-soc` repository.
```bash
$ svdconv Secure_IoT.svd --generate header --fields struct --strict -v -o svd_out/ --create-folder
```