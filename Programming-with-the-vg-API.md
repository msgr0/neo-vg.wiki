<!-- !test program bash -eo pipefail -->

You can use the graph data structures used by `vg` in your own programs. Different data structures, useful for different purposes, are packaged in different vg-ecosystem libraries.

## Starting a `libbdsg` project

The most useful vg-ecosystem library is [libbdsg](https://github.com/vgteam/libbdsg), which provides the basic **b**i-**d**irected **s**equence **g**raph implementations that `vg` uses to store and manipulate graphs.

To use this library in a C++ project, you can add it as a Git submodule, and use it from your project's CMake-based build system with `add_subdirectory`:

<!-- !test check Set up project -->
```
mkdir myproject
cd myproject
git init

mkdir deps
cd deps
git submodule add https://github.com/vgteam/libbdsg.git
cd libbdsg
git checkout 53918890fe8c66c2295404c438fddb01d1b8d42a
git submodule update --init --recursive
cd ../..

cat >CMakeLists.txt <<'EOF'

cmake_minimum_required(VERSION 3.10)
project(myproject VERSION 0.0.1)

set(CMAKE_CXX_STANDARD 14)

# We will not need libbdsg's Pythin bindings
set(BUILD_PYTHON_BINDINGS OFF CACHE INTERNAL "" FORCE)
# We also will not need its Doxygen docs
set(RUN_DOXYGEN OFF CACHE INTERNAL "" FORCE)
add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/deps/libbdsg")

EOF
```

Then you can build the project:

<!-- !test check Build project initially -->
```
cd myproject
mkdir build
cd build
cmake ..
make -j $(nproc)
```

To actually use the library, you will need to define a CMake target for your code, and connect it to the `libbdsg` library target:

<!-- !test check Add executable -->
```
cd myproject
mkdir src
cat >src/main.cpp <<'EOF'

int main(int argc, char** argv) {
    return 0;
}

EOF

cat >>CMakeLists.txt <<'EOF'

add_executable(myproject ${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp)
target_link_libraries(myproject libbdsg)

EOF
(cd build && cmake ..)
```

## Using libbdsg to load and access a graph

Let's access node and edge data from an example graph.

### Converting formats

First, we need to get a graph in the correct format. Since libbdsg can't yet read GFA format, we can use `vg` to convert to the `HashGraph` format, which it can understand. 

<!-- !test check Download and convert graph format -->
```
cd myproject
wget -q https://raw.githubusercontent.com/vgteam/vg/ffd491375f7e6d97c63598e35fefc653c9aea286/test/graphs/cactus-BRCA2.gfa
vg convert --hash-out cactus-BRCA2.gfa >cactus-BRCA2.vg
```

Then we can check to make sure we have the right format:

<!-- !test in Check graph format -->
```
cd myproject
vg stats --format cactus-BRCA2.vg
```

Since we want to load the graph with a `bdsg::HashGraph`, make sure this says:

<!-- !test out Check graph format -->
```
format: HashGraph
```

If you have a graph that isn't a HashGraph, you would need to either use a different libbdsg class (`bdsg::PackedGraph` or `bdsg::ODGI`), or else convert to a supported libbdsg format with `vg`, like we do above.

### Loading a HashGraph

Once you have a HashGraph, you can load it like this:

<!-- !test check Add code to load graph and report node count -->
```
cd myproject
cat >src/main.cpp <<'EOF'

#include <bdsg/hash_graph.hpp>
#include <iostream>

int main(int argc, char** argv) {
    // Make an empty graph
    bdsg::HashGraph graph;
    // Populate it by loading the graph from the given filename
    graph.deserialize("cactus-BRCA2.vg");
    
    // Report the number of nodes in the graph
    std::cout << "Graph has " << graph.get_node_count() << " nodes." << std::endl;
    return 0;
}
EOF

# Build the program
(cd build && make -j $(nproc))
```

When you run the program:

<!-- !test in Report node count -->
```
cd myproject
./build/myproject
```

You should get the right node count:

<!-- !test out Report node count -->
```
Graph has 1134 nodes.
```

### Reading nodes, edges, and sequences

Coming soon! See also the [Python tutorial](https://bdsg.readthedocs.io/en/master/rst/tutorial.html#traversing-edges).

### Method Documentation

A `bdsg::HashGraph` implements [`handlegraph::MutablePathDeletableHandleGraph`](https://vgteam.github.io/vg/classhandlegraph_1_1MutablePathDeletableHandleGraph.html), a full-featured interface for a graph that stores embedded paths, and supports modification and deletion of graph elements.

## Using predefined algorithms

In addition to directly working with the graph, you can use predefined algorithms from [libhandlegraph](https://github.com/vgteam/libhandlegraph), a dependency that libbdsg brings along. You can find [a list of available algorithms in the Doxygen documentation](https://vgteam.github.io/vg/namespacehandlegraph_1_1algorithms.html).

### Using Depth-First Search to find a subgraph around a node

Coming soon!

## Cleaning up

If you are done with the tutorial and don't need your project anymore, you can get rid of it:

<!-- !test check Clean up project -->
```
rm -Rf myproject
```
