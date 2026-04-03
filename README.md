# Algorithm Polyglot

A collection of computational mathematics and optimization algorithms implemented across **C++**, **Rust**, and **Python**.

## Motivation

This project explores algorithm implementation across multiple programming languages, enabling:

- **Performance comparison** between compiled and interpreted languages
- **Portability** for different deployment environments
- **Language interop** via C++/Rust FFI or Python bindings
- **Educational value** showing algorithmic patterns in different paradigms

## Repository Structure

Each algorithm has parallel implementations:

| Algorithm             | C++                                                      | Rust                                                   | Python                                             |
| --------------------- | -------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------- |
| Ellipsoid Method      | [ellalgo-cpp](https://github.com/luk036/ellalgo-cpp)     | [ellalgo-rs](https://github.com/luk036/ellalgo-rs)     | [ellalgo](https://github.com/luk036/ellalgo)       |
| Physical Design       | [physdes-cpp](https://github.com/luk036/physdes-cpp)     | [physdes-rs](https://github.com/luk036/physdes-rs)     | [physdes-py](https://github.com/luk036/physdes-py) |
| Network Optimization  | [netoptim-cpp](https://github.com/luk036/netoptim-cpp)   | [netoptim-rs](https://github.com/luk036/netoptim-rs)   | [netoptim](https://github.com/luk036/netoptim)     |
| Projective Geometry   | [projgeom-cpp](https://github.com/luk036/projgeom-cpp)   | [projgeom-rs](https://github.com/luk036/projgeom-rs)   | [projgeom](https://github.com/luk036/projgeom)     |
| Rational Trigonometry | [rat-trig-cpp](https://github.com/luk036/rat-trig-cpp)   | [rat-trig-rs](https://github.com/luk036/rat-trig-rs)   | [rat-trig](https://github.com/luk036/rat-trig)     |
| Checkpointing         | [ckpttn-cpp](https://github.com/luk036/ckpttn-cpp)       | [ckpttn-rs](https://github.com/luk036/ckpttn-rs)       | [ckpttnpy](https://github.com/luk036/ckpttnpy)     |
| LDS Generation        | [lds-gen-cpp](https://github.com/luk036/lds-gen-cpp)     | [lds-rs](https://github.com/luk036/lds-rs)             | [lds-gen](https://github.com/luk036/lds-gen)       |
| Gray Code             | gray-code-cpp                                            | [gray-code-rs](https://github.com/luk036/gray-code-rs) | [gray-code](https://github.com/luk036/gray-code)   |
| ECGen                 | [ecgen-cpp](https://github.com/luk036/ecgen-cpp)         | [ecgen-rs](https://github.com/luk036/ecgen-rs)         | [ec-gen](https://github.com/luk036/ec-gen)         |
| CSD Conversion        | [csd-cpp](https://github.com/luk036/csd-cpp)             | [csd-rs](https://github.com/luk036/csd-rs)             | [csdigit](https://github.com/luk036/csdigit)       |
| Fractions             | [fractions-cpp](https://github.com/luk036/fractions-cpp) | [fractions-rs](https://github.com/luk036/fractions-rs) | -                                                  |
| Netlist/Hypergraph    | [netlistx-cpp](https://github.com/luk036/netlistx-cpp)   | [netlistx-rs](https://github.com/luk036/netlistx-rs)   | [netlistx](https://github.com/luk036/netlistx)     |
| Directed Graph        | [digraphx-cpp](https://github.com/luk036/digraphx-cpp)   | [digraphx-rs](https://github.com/luk036/digraphx-rs)   | [digraphx](https://github.com/luk036/digraphx)     |
| Graph/Network         | [xnetwork-cpp](https://github.com/luk036/digraphx-cpp)   | -                                                      | -                                                  |

## Domain Areas

### 1. Optimization & Linear Programming

- **Ellipsoid Method**: Khachiyan's algorithm for linear programming
- **LMI Solver**: Linear Matrix Inequalities
- **Primal-Dual Approximation**: Approximation algorithms

### 2. Physical Design (VLSI)

- **Checkpointing**: Circuit partitioning algorithms
- **Netlist/Hypergraph**: Graph representations for chip design
- **Physical Design**: Floorplanning, placement, routing

### 3. Computational Geometry

- **Projective Geometry**: Homogeneous coordinates, cross-ratio
- **Rational Trigonometry**: Framework without trig functions
- **n-Sphere**: Low-discrepancy sequences on spheres

### 4. Numerics

- **Canonical Signed Digit**: Non-adjacent form representation
- **Polynomial Root-finding**: Bairstow's method, Jenkins-Traub
- **Low-Discrepancy Sequences**: Quasi-random number generation

### 5. Graph Algorithms

- **XNetwork** ([xnetwork-cpp](https://github.com/luk036/xnetwork-cpp)): NetworkX-inspired C++ graph library (20⭐)

## Language Comparison

| Aspect             | C++   | Rust  | Python |
| ------------------ | ----- | ----- | ------ |
| **Performance**    | ★★★★★ | ★★★★★ | ★★☆☆☆  |
| **Memory Safety**  | ★★☆☆☆ | ★★★★★ | ★★★★★  |
| **Ecosystem**      | ★★★★☆ | ★★★★☆ | ★★★★★  |
| **FFI Support**    | ★★★★★ | ★★★★☆ | ★★★★☆  |
| **Learning Curve** | ★★★☆☆ | ★★☆☆☆ | ★★★★★  |

## Build Systems

### C++ Projects

- **CMake**: Primary build system
- **Xmake**: Alternative for some projects
- **Conan**: Package management

### Rust Projects

- **Cargo**: Standard Rust build tool
- **clippy**: Linting
- **cargo fmt**: Formatting

### Python Projects

- **pip/poetry**: Package management
- **pytest**: Testing
- **mypy**: Type checking

## Quick Start

### C++

```bash
git clone https://github.com/luk036/ellalgo-cpp
cmake -B build && cmake --build build
./build/ellalgo_test
```

### Rust

```bash
cargo install --git https://github.com/luk036/ellalgo-rs
```

### Python

```bash
pip install physdes-py
```

## Contributing

1. Choose an algorithm domain
2. Implement in your preferred language
3. Follow existing naming conventions (`{name}-{lang}`)
4. Add CI workflow
5. Cross-link in this README

## License

See individual repositories for license information.

## Related Links

- [Personal Homepage](https://luk036.github.io)
- [XNetwork C++](https://github.com/luk036/xnetwork-cpp) - Our most popular project
- [Papers Repository](https://github.com/luk036/papers)
