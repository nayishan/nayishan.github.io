---
layout: default
title: About
permalink: /about/
---
I'm **{{ site.title }} ({{ site.chinese_name }})**. My database kernel work focuses on PostgreSQL storage and transactions. I follow changes from a dirty buffer through WAL insertion and checkpoint writeback to the point where recovery can safely replay them. I also study database infrastructure for AI workloads.

## Umbra

I built Umbra to investigate the cost of full-page images in WAL. The prototype keeps a block's logical identity stable while changing where the storage manager writes its contents. A key part of the work is deciding when a checkpoint has made an older physical slot safe to reuse.

I shared the design and initial TPC-C measurements on [pgsql-hackers]({{ site.rfc }}). The [prototype branch on GitHub]({{ site.umbra }}) contains the implementation.

## Contact

[{{ site.email }}](mailto:{{ site.email }}) · [GitHub @nayishan]({{ site.profile }})
