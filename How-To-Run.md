
## MacOS

# Install cassandra 2.1

~~~~
brew install cassandra@2.1
~~~~

# Issues downgrading cassandra 3
- Remove properties from yaml files cassandra.yaml (/usr/local/etc/cassandra/cassandra.yaml)
- Remove log files in /usr/local/var/lib/cassandra/commitlog/

