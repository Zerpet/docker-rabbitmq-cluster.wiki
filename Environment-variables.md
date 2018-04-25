This section contains the environment variables that can be used to customize the deployment.

- `NODENAME`: String ( default: _rabbit_ )
- `ENABLE_RAM` -> Boolean ( default: _false_ )
- `CLUSTER_WITH` -> String ( empty/no default )
- `RABBITMQ_ERLANG_COOKIE` -> String ( random generated )
- `RABBITMQ_DEFAULT_USER` -> String ( default: _guest_ )
- `RABBITMQ_DEFAULT_PASS` -> String ( default: _guest_ )
- `RABBITMQ_DEFAULT_VHOST` -> String ( default: _"/"_ )
- `RABBITMQ_SERVER_ADDITIONAL_ERL_ARGS` -> String ( empty/no default )

The variable `RABBITMQ_ERLANG_COOKIE` is very important because RabbitMQ uses this information to communicate betweek the brokers; it is also used by command line tools (e.g. `rabbitmqctl`). If the Erlang cookie is different between two nodes, the broker will refuse to join the cluster.