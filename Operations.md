> [Wiki](Home) ▸ **Operations**

_Please see the [[Examples]] to best understand how to use **flink-htm**._

## Imports
To get started, import the **flink-htm** API into your streaming program.

#### Java
```
import org.numenta.nupic.flink.streaming.api.HTM;
```

#### Scala
```
import org.apache.flink.streaming.api.scala._
import org.numenta.nupic.encoders.scala._
import org.numenta.nupic.flink.streaming.api.scala._
```

## DataStream Transformations
**flink-htm** provides transformations of Flink DataStreams for online learning with HTM.

Here's a usage example:
```
val anomalyScores: DataStream[(DateTime,Double)] = env
      .addSource(nycTraffic)
      .keyBy("streamId")
      .learn(network)
      .resetOn(input => input.isStartOfDay)
      .select(inference => (inference._1.datetime, inference._2.getAnomalyScore))
```

### `Learn`
_DataStream → HTMStream_

Processes each input element with a global HTM model to produce an inference element.  _Consider using a keyed stream to improve program parallelism._

The learn function accepts a network specification as described in the next section.

### `Learn`
_KeyedStream → HTMStream_

Processes each input element of a keyed data stream with a separate HTM model for each key.

### `Select`
_HTMStream → DataStream_

Transforms each inference produced by the HTMStream.  For each input element, each corresponding inference contains:
- an anomaly score for that input, and
- results computed by the algorithms contained in the configured HTM network, typically prediction data.

**Statefulness**: Keep in mind that predictions relate to future inputs.  To compare a predicted value to an actual value, a stateful function is needed to store the prediction.   See [Working with State](https://ci.apache.org/projects/flink/flink-docs-release-1.0/apis/streaming/state.html) for more information.  The HotGym example [demonstrates](https://github.com/nupic-community/flink-htm/blob/088da9b94905eab022c901fb742d58ed19537862/flink-htm-examples/src/main/scala/org/numenta/nupic/flink/streaming/examples/hotgym/HotGym.scala#L77) how to use `mapWithState`
to correctly compare a predicted value with the actual value.

### `Reset`
_HTMStream → HTMStream_

Apply a reset function to the HTMStream to identify inputs that represent the start of a temporal sequence.   For example, given a stream with the repeating sequence `A,B,C,D,E`, apply a reset function that returns `true` whenever 'A' is encountered.

**Statefulness**:  Use a stateful reset function for complex sequences, such as when the _end_ of a sequence is easiest to identify.

## Reliability
The **flink-htm** operators fully support the checkpointing mechanism of Flink.    At checkpoint time, the HTM model is saved to checkpoint storage.   In the event of failure, the HTM model is restored to the most recent checkpoint.   The program should resume normally without loss of learned state.

**Note on savepoints**: the stored format of HTM models does not support format upgrades.   Do not upgrade the **flink-htm** dependency in an application with which you expect to restore a savepoint.