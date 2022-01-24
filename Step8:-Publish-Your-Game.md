We have provided you with a publishing tool in the `tools` directory.
You can run `./publish.sh` in that directory and we would help you publish your whole game!

If you need to change your encryption password, just modify the `kernel/crypto/aes.cc`:
```c++
AES::AES() : _password() {
    _password = "{{{{PASSWORD}}}}"; // use your own password here
    assert(_password.length() <= 16);

    while (_password.length() < 16) {
        _password += '\0';
    }

    extendKey();
}
```