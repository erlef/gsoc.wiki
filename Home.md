The Erlang Ecosystem Foundation participates in [Google Summer of Code (GSoC)](https://summerofcode.withgoogle.com). ErlEf is a great place to spend a summer learning, coding, participating and contributing in Erlang, Elixir, LFE, and other technologies based on the BEAM. We are an exciting open source foundation with a vibrant community of projects, and we look forward to your application and your project ideas!

In this page, we will list projects (alphabetically) that are participating in the GSOC. Click on the project below to see all proposals/ideas related to that project:


# Communication

Please reach out to us on the [ErlEF Summer of Code](https://groups.google.com/forum/#!forum/gsoc-erlef) mailing list .

# Current Year

ErlEf is planning to participate in GSoC 2020. Please stay tuned before the official announcement (Q1'2020).

## Project Ideas

If you are a project maintainer and consider mentoring during the GSoC 2020 cycle, please add your projects and list of ideas below:

  * [Elixir proposals](https://github.com/erlef/gsoc/wiki/Project:-Elixir) - Elixir is a dynamic, functional language designed for building scalable and maintainable applications that runs on top of the Erlang VM.

### Barrel (https://barrel-db.org)

*Handle replication using the Yggdrasil Network*

* Description: Barrel use [erlang-libp2p](https://github.com/helium/erlang-libp2p) and HTTP to handle the replication in a P2P manner. The idea is to add the support of the Yggdrasil network to handle End-to-end encrypted IPv6 networking.
* Recommended Skills: Erlang
* Mentor: Benoît Chesneau

*Support Cold/Hot Tiers storage in Barrel*

* Description: Barrel uses RocksDB as its storage layer, currently RocksDB support assigns a list of path, newer data is placed into paths specified earlier in the list while older data gradually moves to paths specified later in the list. For example we may use a 300GB fast local SSD as the first path, and a 2TB HDD disk as the second path, and an 16TB remote network disk as the last path. If there is some older but frequently accessed data, it will be cached in memory but need then to handle memory limitations. 
* Recommended Skills: Erlang, RocksDB
* Mentor: Benoît Chesneau

*Native Erlang Storage*

* Description:  Barrel uses RocksDB written in C++ as its storage layer. This could be difficult sometimes to use barrel in embedded world due to platform compatibility issues or limited resources. The idea is to provide a pluggable native storage based for example on Leveled a pure K/V database in erlang to replace it. 
* Recommended Skills: Erlang,
* Mentor: Benoît Chesneau
