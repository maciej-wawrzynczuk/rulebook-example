# Ansible rulebook example

## Install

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

## Example rulebook

```yaml
--
- name: Rulebook example
  hosts: localhost
  sources:
    - eda.builtin.webhook:
        host: 127.0.0.1
        port: 8000

  rules:
    - name: Say hello
      condition: event.payload.message == "hello"
      actions:
        - run_playbook:
            name: greet.yml
```

## Playbook to execute

```yaml
---
- name: Answer to hello
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Say hello
      ansible.builtin.debug:
        msg: Hello my dear webhook
```

## An inventory

```yaml
ungrouped:
  hosts:
    localhost:
      ansible_connection: local
```

## Run it

The command: `ansible-rulebook -i inventory.yml --rulebook a_webhook.yml --verbose`

The output:

```text
(rulebook-example) macwawrz@LPL-5CD549C01S:~/proj/rulebook-example$ ansible-rulebook -i inventory.yml --rulebook a_webhook.yml --verbose
2026-04-10 10:45:19,678 - ansible_rulebook.app - INFO - Starting sources
2026-04-10 10:45:19,679 - ansible_rulebook.app - INFO - Starting rules
2026-04-10 10:45:19,680 - drools.ruleset - INFO - Using jar: /home/macwawrz/proj/rulebook-example/.venv/lib/python3.12/site-packages/drools/jars/drools-ansible-rulebook-integration-runtime-1.0.11-SNAPSHOT.jar
2026-04-10 10:45:20 691 [main] INFO org.drools.ansible.rulebook.integration.api.rulesengine.MemoryMonitorUtil - Memory occupation threshold set to 90%
2026-04-10 10:45:20 692 [main] INFO org.drools.ansible.rulebook.integration.api.rulesengine.MemoryMonitorUtil - Memory check event count threshold set to 64
2026-04-10 10:45:20 693 [main] INFO org.drools.ansible.rulebook.integration.api.rulesengine.MemoryMonitorUtil - Exit above memory occupation threshold set to false
2026-04-10 10:45:20 706 [main] INFO org.drools.ansible.rulebook.integration.api.rulesengine.AbstractRulesEvaluator - Start automatic pseudo clock with a tick every 100 milliseconds
2026-04-10 10:45:20,739 - ansible_rulebook.engine - INFO - load source eda.builtin.webhook
2026-04-10 10:45:20,839 - ansible_rulebook.engine - INFO - loading source filter eda.builtin.insert_meta_info
2026-04-10 10:45:20,843 - ansible_rulebook.engine - INFO - Waiting for all ruleset tasks to end
2026-04-10 10:45:20,843 - ansible_rulebook.rule_set_runner - INFO - Waiting for actions on events from Rulebook example
2026-04-10 10:45:20,843 - ansible_rulebook.rule_set_runner - INFO - Waiting for events, ruleset: Rulebook example
2026-04-10 10:45:20 844 [drools-async-evaluator-thread] INFO org.drools.ansible.rulebook.integration.api.io.RuleExecutorChannel - Async channel connected
2026-04-10 10:46:23,568 - aiohttp.access - INFO - 127.0.0.1 [10/Apr/2026:10:46:23 +0200] "POST / HTTP/1.1" 200 152 "-" "curl/8.5.0"

PLAY [Answer to hello] *********************************************************

TASK [Say hello] ***************************************************************
ok: [localhost] => {
    "msg": "Hello my dear webhook"
}

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

## Resources

Curl command to trigger it:

```shell
curl -X POST http://localhost:8000 \
  -H "Content-Type: application/json" \
  -d '{
    "message": "hello"
  }'
```

## References

- [ansible-rulebook git](https://github.com/ansible/ansible-rulebook)
