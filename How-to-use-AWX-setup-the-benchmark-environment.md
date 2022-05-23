# How to use AWX setup the benchmark environment

## Topology

<img src="https://user-images.githubusercontent.com/965612/167786494-d1b6b528-b3ac-496c-aa27-6f53e34703a3.png" width="800" height="400"/>

## Playbooks

The playbook used to setup the proxy benchmark environment is located in the `proxy/ansible`

### Inventory

The inventory file will include several groups:

* `pipy_repo`: the only one host which will be installed as pipy repo, the content in `proxy/ansible/pipy-repo`will be pushed to repo
* `client_group`: the client hosts, will be configured as load generator
* `proxy_group`: is a virtual group, will be genrated based on the ansible variable `os` and `arch`
* `upstream_group`: the upstream hosts
* `[{{os}}_{{arch}}]`: put proxy hosts in these group based on its os type and architecture, current os type is `generic_linux` by default. architecture could be: `x86_64`, `aarch64` and `loongarch64`

### Run playbook

The playbook accept 3 parameters: `os`, `arch`and `pipy_version`. pipy version could be `nightly-xxx` or release tag version, e.g. `0.30.0`

```bash
ansible-playbook -i inventory main.yml -e pipy_version=nightly-202205110231 -e os=generic_linux -e arch=loongarch64
```

## AWX API

The playbook could be configured as a job template in AWX and trigger via AWX HTTP API

```bash
curl -u username:password \
    -XPOST \
    -H "Content-Type: application/json" \
    http://{AWX_API}/api/v2/job_templates/{template_id}/launch/ \
    -d @extra_vars.json
```

set ansible extra vars in the JSON format, if you want to deploy the proxy only, set `limit` to the proxy IP and the pipy repo ip.

```json
{
        "limit": "192.168.1.1,192.168.1.2",
        "extra_vars": {
                "os": "generic_linux",
                "arch": "loongarch64",
                "pipy_version": "nightly-202205110231"
        }
}
```

will get job id in the return value

```json
{
  "job": 23,
  "ignored_fields": {},
  "id": 23,
  "type": "job",
  "url": "/api/v2/jobs/23/",
  ...
}
```

### AWX API reference

https://docs.ansible.com/ansible-tower/latest/html/towerapi/api_ref.html