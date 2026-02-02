# Distributed-computing_Assn5
## Mini MapReduce on Amazon EMR

Platform:
Amazon EMR with Hadoop MapReduce

Dataset:
Simple English Wikipedia dump (corpus.txt)

HDFS:
hdfs dfs -put corpus.txt /user/hadoop/input/

Run command:
hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming.jar \
 -input /user/hadoop/input/ \
 -output /user/hadoop/output/ \
 -mapper "python3 mapper.py" \
 -reducer "python3 reducer.py" \
 -file mapper.py \
 -file reducer.py

Experiment:
Input size comparison (small vs large dataset)

Result:
Larger input data resulted in longer execution time and larger output.
