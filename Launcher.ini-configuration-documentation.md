Launcher provides a single INI file to configure the various subsystems. 

First we check if there's a `launcher.ini` in the same directory as the loki-launcher script called (for non-global installations). 

Then we check for `/etc/loki-launcher/launcher.ini` (for global installations).

`[launcher]` section options

| key | type | required? | auto-detectable? | default value | description | added |
| --- | ---- | --------- | ---------------- | ------------- | ----------- | ----- |
| interactive | boolean | no | no | false | special debug mode | 0.0.1 |
| docker | boolean | no | no | false | special docker mode | 0.0.1 |
| prefix | path | no | no | /opt/loki-launcher | where loki-launcher install is based | 0.0.1 |
| var_path | path | no | no | $PREFIX/var | where loki-launcher various information | 0.0.1 |
| publicIPv4 | ip | no | yes | auto-detected | public IP of your node | 0.0.8 |
| network | string | no | no | main | which network to configure for | 0.0.9 |
| user | string | no | no | snode | which user to configure for | 0.0.10 |
| group | string | no | no | snode | which group to configure for | 0.0.10 |
| data_dir | path | no | no | ~/.loki[/testnet] | where to place blockchain, storage and network server data, currently broken in 1.x | 0.0.9 |

`[blockchain]` section options

| key | type | default value | sample value  | required? | auto-detectable? |
| --- | -----| ------------- | ------------- | --------- | ---------------- |
| binary_path | file path | | src/loki/build/release/bin/lokid | no | no |
| restart     | boolean | false | true | no | no |
| network     | string | main | main, test, demo or staging | no | no |
| rpc_ip      | ip | 127.0.0.1 | yes | no |
| rpc_port    | port | 22023,38154,38157| 0 | no | no |
| rpc_user    | string | user | yes | no |
| rpc_pass    | string | pass | yes | no |
| zmq_port    | port | 22024,38154,38158| 0 | no | no |
| p2p_port    | port | 22022,38153,38156 | 0 | no | no |
| data_dir    | path | ~/.loki[/testnet] | loki_data | no | no |
| qun_port    | port | 22025 | 0 | no | no |

`[network]` section options

| key | sample value | type | required? | auto-detectable? |
| --- | ------------ | ---- | --------- | ---------------- |
| enabled         | true | boolean | no | no |
| binary_path     | /opt/loki-launcher/bin/lokinet | file path | yes | no |
| bootstrap_url   | https://seed.lokinet.org/lokinet.signed | url | no | no |
| bootstrap_path  | ~/.lokinet/bootstrap.signed | file path | no | yes |
| rpc_ip          | 127.0.0.1 | ip | no | no |
| rpc_port        | 28082 | port | no | no |
| public_ip       | 206.81.100.1 | ip | no | yes |
| public_port     | 1090 | port | no | no |
| internal_port   | 1090 | port | no | no |
| dns_ip          | 127.0.0.1 | ip | no | yes |
| dns_port        | 53 | port | no | yes |
| ifname          | lokinet0 | string up to 16 characters | no | yes |
| ifaddr          | 10.0.0.1/8 | network | no | yes |
| netid           | service | string up to 8 characters | no | yes |
| nickname        | ldl | string | no | no |
| verbose         | true | boolean | no | no |
| auto_config_test_host | www.google.com | string | no | no |
| auto_config_test_port | 80 | port | no | no |
| testnet         | true | boolean | no | yes |
| data_dir | ~/.loki/network | path | no | no |
| netdb | /usr/src/app | path | no | no |

`[storage]` section options

| key | sample value | type | required? | auto-detectable? |
| --- | ------------ | ---- | --------- | ---------------- |
| enabled         | true | boolean | no | no |
| binary_path      | /opt/loki-launcher/bin/loki-storage | file path | yes | no |
| port             | 22021 | port | no | no |
| lmq_port         | 22020 | port | no | no |
| log_level        | debug | string | no | no |
| output_log       | logs | path | no | no |
| data_dir      | ~/.loki/storage | file path | no | no |

`[web_api]` section options

| key | default value | type | required? | auto-detectable? |
| --- | ------------ | ---- | --------- | ---------------- |
| enabled  | true | boolean | no | yes |
| ip       | 127.0.0.1 | ip | no | yes |
| port     | 22020 | port | no | yes |
