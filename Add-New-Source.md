The plugin system has been greatly simplified after https://github.com/chrislusf/gleam/pull/40

### Background

The old plugin system is rather complicated. There were multiple interfaces, each is basically one concept to understand first. It works, but it is so complicated that myself is intimidated by the complexity that I am hesitant to add any new data sources.

### Data Source API

Here is how the new plugin system works. Each data source need to implement one function:

    type Sourcer interface {
    	Generate(*Flow) *Dataset
    }

Simple enough? Yes. Conceptually this is it. Starting with a flow to generate a dataset.

### How it works

Here are the an example implementation for Cassandra data source.

    func (s *CassandraSource) Generate(f *flow.Flow) *flow.Dataset {
    	return s.genShardInfos(f).RoundRobin(s.Concurrency).Mapper(MapperReadShard)
    }

`genShardInfos(f)` will generate an initial dataset with a list of `CassandraShardInfo` objects. 
The `CassandraShardInfo` objects are distributed to a few number of executors. Each executor takes one `CassandraShardInfo` objectm, connect to the source, and read the corresponding Cassandra shard.

It should be obvious that since `CassandraShardInfo` objects are sent to remote executors, the objects should be serializable and deserializable. 

With this simple `Sourcer` interface, an actual data source can be implemented in pure Go in any way you want, without any other interfaces.

### Note

Gleam Agent runs agnostic to the data sources. So no need to rebuild or restart agent at all. 

### What I chose not to do

1. The `MapperReadShard` is a pure Go function. Before the change, this was done via an "instruction" that `gleam agent` must know how to execute. So adding a new data source would require re-compiling and re-installing `gleam agent`! By moving to a pure go function, new data source can be added directly to the driver program. `gleam agent` only treat the data source as one common mapper task in Go.

2. `CassandraShardInfo` object should be serializable and deserializable. Here I chose to avoid another interface for this, which can be done by a few lines of code in Go via gob.

3. Data partitioning is determined by the number of `CassandraShardInfo` objects generated from `genShardInfos(f)`. One `CassandraShardInfo` object corresponds to one data partition.