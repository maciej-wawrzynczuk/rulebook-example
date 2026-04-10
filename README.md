# Ansible rulebook example

Initialize your project. For example:

```shell
 mkdir rulebook-example
 cd rulebook-example/
 uv add ansible-dev-tools
 uv add ansible-rulebook
 ```

 You may remove `main.py`. :)

You're going to need a java... For example: `sudo apt install openjdk-25-jre`.
Activate your virtual environment: `. .venv/bin/activate`.

If you've done everything right - you should be able to do something like that:

```text
(rulebook-example) macwawrz@LPL-5CD549C01S:~/proj/rulebook-example$ ansible-rulebook --version
ansible-rulebook [1.2.2]
  Executable location = /home/macwawrz/proj/rulebook-example/.venv/bin/ansible-rulebook
  Drools_jpy version = 0.3.14
  Java home = /usr/lib/jvm/java-25-openjdk-amd64
  Java version = 25.0.2
  Ansible core version = 2.20.4
  Python version = 3.12.3
  Python executable = /home/macwawrz/proj/rulebook-example/.venv/bin/python3
  Platform = Linux-6.6.87.2-microsoft-standard-WSL2-x86_64-with-glibc2.39
  ```

## References

- [ansible-rulebook git](https://github.com/ansible/ansible-rulebook)
