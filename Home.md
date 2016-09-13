# Overview

Kinesis Tee is like [Unix tee](https://en.wikipedia.org/wiki/Tee_%28command%29), but for Kinesis streams. Use it to:

1. Transform the format of a Kinesis stream
2. Filter records from a Kinesis stream based on rules
3. Write a Kinesis stream to another Kinesis stream

Rules to apply to your Kinesis stream (e.g. for filtering) are written in JavaScript.

# For devops users

If you're looking to set up Kinesis Tee to connect two Kinesis streams in the same, or different regions - this guide is for you:

* **[GUIDE FOR DEVOPS USERS](https://github.com/snowplow/kinesis-tee/wiki/Guide-for-devops-users)**

# For developers

If you want to contribute a feature to Kinesis Tee, see here:

* **[GUIDE FOR DEVELOPERS](https://github.com/snowplow/kinesis-tee/wiki/Guide-for-developers)**