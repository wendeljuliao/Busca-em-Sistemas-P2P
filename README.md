# Busca-em-Sistemas-P2P

Web app that loads a peer-to-peer network from a text file, draws it as a graph and searches it for a resource, starting from a node you choose. Made with [@leotor4](https://github.com/leotor4) for a course at UNIFOR.

![Flooding search from n1 finding r10 on n6](docs/preview.png)

## Search algorithms

Every search is limited by a TTL. There are four options:

- **Flooding**: each node passes the query to all of its neighbours.
- **Informed flooding**: flooding, plus each node remembers which neighbour holds which resource, so later searches can be answered from that cache.
- **Random walk**: the query moves through neighbours in random order.
- **Informed random walk**: random walk with the same cache.

After a search the app shows how many nodes were visited, how many messages were exchanged and which node holds the resource.

## Network file

```
num_nodes: 6
min_neighbors: 1
max_neighbors: 6
resources:
n1: r1, r2, r3
n2: r4, r5
n3: r6
n4: r7
n5: r9
n6: r10
edges:
n1, n2
n1, n3
n2, n4
n4, n5
n3, n6
```

A file is rejected when a node has no edges, has fewer or more neighbours than `min_neighbors` and `max_neighbors` allow, has no resources, or has an edge to itself. `src/assets` has a valid example (`config.txt`) and one invalid file for each rule.

## Running

```bash
npm install
npm run dev
```

Open the address Vite prints, choose a file from `src/assets`, then fill in the start node (for example `n1`), the resource (`r10`) and the TTL.

## Known issues

- `npm run build` fails: `tsc` reports type errors, and Vite 4 can't parse the ESM bundle of `vis-network`, which `react-vis-network-graph` uses. The dev server works.
- The interface is in Portuguese.
