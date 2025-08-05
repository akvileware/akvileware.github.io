---
layout: post
title:  "Quick fix: PyArrow core dumped on group_by"
date:   2025-08-05
categories: pyarrow, quick fix 
---

This quick fix is about a `vector::_M_default_append` error in the PyArrow library. This post will also show how you can significantly improve `group_by` performance by first converting categorical string columns to an integer or boolean data type.

Recently we encountered a strange C++ error while using pyarrow library:

```
terminate called after throwing an instance of 'std::length_error'
what():  vector::_M_default_append
Aborted (core dumped)
```

The running script had enough memory and the issue was persistent.

After more digging, we found that the error occurred when processing a particular 20 GB chunk of Binance futures trade data. When we split the data into smaller intervals, the error disappeared. Even shifting the intervals to check the seams didn't cause the error to reappear unless the original 20 GB chunk was used. Other big chunks of the same type of data were fine. This suggested the error was related to the underlying data, but no specific subset seemed to be at fault so the data size played a role too. While this was useful context, it was hard to investigate further.

I then narrowed in on the operation causing the error:

{% highlight python %}
grouped = table.group_by(['ts_ceiling', 'side']).aggregate([
('tradeId', 'count')
])
{% endhighlight %}

Where the ‘ts_ceiling’ column is calculated as: 

{% highlight python %}
ts_ceiling = pc.ceil_temporal(arrow_data['ts'], multiple=1, unit='millisecond')
{% endhighlight %}

In our setup, 'ts_ceiling' is a datetime column, and 'side' is a string column with either 'buy' or 'sell'. I didn't think different data types in the group_by expression were the problem, as other tests with various data sizes had no issues. However, I suspected the variable-length string column was the likely culprit, as strings often require special handling.

(Here, we'll go straight to the solution, but rest assured, this step involved a lot of head-scratching and slow testing of other hypotheses on this painfully large dataset.)

The solution was to convert the 'side' column into a boolean column and then group by it:

{% highlight python %}
bool_column = pc.if_else(
    pc.equal(group_table['side'], 'buy'),
    pa.scalar(True),
    pa.scalar(False)
)
group_table_with_combined = group_table.append_column("bool_side", bool_column)
keys  = ['ts_ceiling', 'bool_side']
grouped = group_table_with_combined.group_by(keys).aggregate([
    ('tradeId', 'count')
])
{% endhighlight %}

What was unexpected was that this code was also significantly faster than grouping directly from the string column, even with the conversion time included! The rough numbers on a 6GB dataset were:

* Plain `group_by`: **33.34s**
* Convert to bool + `group_by`: **4.9s**

In my experiment, converting the string column to an integer also performed similarly fast.

I'm still baffled by the details of this bug (why this particular dataset??), but I'm glad to have found a fix and an optimization in the process.
