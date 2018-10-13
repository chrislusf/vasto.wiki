Here are basic steps to setup Vasto cluster and tests.

```
cd ~/tmp
rm -Rf *; mkdir vasto1 vasto2 vasto3

// on different terminals, run these
vasto master
vasto store --dir=~/tmp/vasto1 --port 8279
vasto store --dir=~/tmp/vasto2 --port 8280
vasto store --dir=~/tmp/vasto3 --port 8281

// start one vasto sehll
vasto shell
  create cluster ks1 dc1 3 1
  use keyspace ks1
  desc ks1 dc1
  delete cluster ks1 dc1

// run these benchmarks
time vasto bench --keyspace=ks1 -n 1 -t put -c 1
time vasto bench --keyspace=ks1 -n 1024000 -c 16

// clean up
vasto shell
  delete cluster ks1 dc1

```