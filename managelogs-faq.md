* **Licensing**
 * [ What are the license/copyright terms applicable to this software ?](#lic)
* **General**
 * [When I start or restart Apache, why doesn't managelogs switch to a new log file ?](#restart)
 * [The size limit I set is sometimes exceeded. Why ?](#size)
* **Compression**
 * [Can I start/stop/restart Apache when using compressed log files ?](#comp_restart)
 * [Which compression type/level should I use (compression ratio vs. CPU load) ?](#comp_ratio)

* * *

# Licensing

## What are the license/copyright terms applicable to this software ?<a name="lic">&nbsp;</a>

The managelogs project (including the logmanager library) is released under
the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0).

For more information about the terms of this license, refer to the link above
or to the [associated FAQ](http://www.apache.org/foundation/licence-FAQ.html).

# General

## When I start or restart Apache, why doesn't managelogs switch to a new log file ?<a name="restart">&nbsp;</a>

managelogs maintains a _status_ file. When it starts or restarts, it recovers
its current state from this file, and reopens the previous active log file.
This way, the generated log files are independant of Apache stop/start/restart
operations.

The correct way to force a log rotation (switch to a newly-created log file)
is to send a SIGUSR1 signal to the managelogs process (whose pid is contained in the _pid_ file in the log directory).

## The size limit I set is sometimes exceeded. Why ?<a name="size">&nbsp;</a>

When compression is off, the limits you set are never exceeded.

When using on-the-fly compression, the individual file size limit can
sometimes be exceeded by up to 100 Kbytes. The reason is that it is almost impossible to
predict accurately the compressed size of a block of data before compression
occurs. managelogs uses an adaptative algorithm to maintain a running estimate
of the compression ratio, and this estimate is generally quite reliable
(remember that we are processing log lines), but it can sometimes be slightly
wrong. In this case, the rotation can occur slightly too late and the resulting
file is slightly bigger than the specified limit.

By construction, this potential error cannot be more than 100 Kbytes. If this
is too much for you, reduce your individual file limit by 100 Kbytes.

# Compression

## Can I start/stop/restart Apache when using compressed log files ?<a name="comp_restart">&nbsp;</a>

Yes. The compression formats we use support concatenation, meaning that data
can be appended to an already existing compressed file. So, there is no
restriction on Apache stop/start/restart operations when compression is on.

Actually, when managelogs is stopped or restarted, the compression engine
flushes the current block of compressed data from memory to disk. Then, it
writes a _trailer_ block (essentially a checksum and a signature) of about 18
bytes to the file. So, one can estimate that restarting Apache causes about 18
bytes to be added to the compressed log file, which is quite negligible if you
don't do it every 10 seconds... :-)

## Which compression type/level should I use (compression ratio vs. CPU load) ?<a name="comp_ratio">&nbsp;</a>

The rule is well known : more CPU power always gives a better compression ratio.

But the relationship is far from linear. Here are some results I got by running about 200 Mbytes of Apache access log through managelogs :

<table border="1" cellpadding="3" cellspacing="0" style="border-collapse: collapse" bordercolor="#111111" id="AutoNumber1" width="642">
  <tr>
    <th width="80" align="center">Compression</th>
    <th width="113" align="center">&nbsp;</th>
    <th width="53" align="center">Fast (1)</th>
    <th width="54" align="center">Best (9)</th>
    <th width="306">
      <p align="center">Comments</th>
  </tr>
  <tr>
    <td rowspan="2" width="80" align="center">gzip</td>
    <td width="113" align="left">Compression ratio</td>
    <td width="53" align="center">1:8</td>
    <td width="54" align="center">1:10</td>
    <td rowspan="2" width="306">Higher level does not compress much better but
      uses a lot more CPU time !</td>
  </tr>
  <tr>
    <td width="113" align="left">Time</td>
    <td width="53" align="center">2</td>
    <td width="54" align="center">7</td>
  </tr>
  <tr>
    <td rowspan="2" width="80" align="center">bzip2</td>
    <td width="113" align="left">Compression ratio</td>
    <td width="53" align="center">1:12</td>
    <td width="54" align="center">1:23</td>
    <td rowspan="2" width="306">Compression efficiency and CPU usage are more
      linearly related. Best compression is twice more efficient than the
      fastest one, and twice slower.</td>
  </tr>
  <tr>
    <td width="113" align="left">Time</td>
    <td width="53" align="center">27</td>
    <td width="54" align="center">40</td>
  </tr>
</table>

or, graphically :

![size_vs_cpu](http://www.tekwire.net/joomla/images/stories/managelogs/managelogs_size_vs_cpu.png)

The figures above should be a good starting point to choose your own
compression parameters.

Personnally, I generally use bz2:best because, even at this level, the CPU
time needed to compress each log line is negligible compared to the CPU time
used to handle the corresponding HTTP request. If I take the above example,
my 200 Mbytes of log data contain about 800,000 lines, meaning that 1 second
of CPU time is needed to compress the log data generated by 20,000 requests,
which is very low compared to the CPU time needed to serve these 20,000
requests (as a comparison, Wikipedia talks about [the slashdot
effect](http://en.wikipedia.org/wiki/Slashdot_effect) as being able to
generate _several hundred to several thousand hits per **minute**_)

Note : the compression ratio has no effect on the time needed to uncompress
the data.

