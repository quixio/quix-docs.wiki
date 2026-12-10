You can use [this link](https://github.com/quixio/quix-docs/pulls?q=is%3Apr+is%3Aclosed+release) to find a list of all the docs releases.

Below is a summary list, you can click the release heading to go to the release details, including all commits.

----
**[Docs Release 2026-12-001 (9 Dec 2026)](https://github.com/quixio/quix-docs/pull/589)**

* Updates imported Quix Streams docs to v3.28.2
* Adds the sections "Slow or shared state storage" and "Backfills and TTL" to Stateful Processing (`advanced/stateful-processing.html`): the TTL sweep time limit (`max_sweep_duration`), the RocksDB compaction controls (`max_background_jobs`, `rocksdict_options_callback`), and what the checkpoint commit timing logs show
* Corrects the `max_evictions_per_flush` default in State TTL to 150,000 per store partition
* Documents that `on_producer_error` also receives Kafka delivery errors for messages produced from a `StreamingDataFrame`, together with the `Row` that failed
* Documents that `bytes` lookup keys are decoded as UTF-8 in the Quix Configuration Service lookup join
* Documents that the CSV Source and CSV Sink preserve line breaks inside quoted fields, and that the Amazon S3 Source follows every S3 listing page
* Fixes typos in the file source pages, the Kafka Replicator Source page and the solar farm tutorial
* Updates Quix Streams API reference

**[Docs Release 2026-10-002 (15 Oct 2026)](https://github.com/quixio/quix-docs/pull/578)**

* Updates imported Quix Streams docs to v3.28.1
* Renames the MA Streaming Open Data page under Advanced to FIA Open Data (`advanced/fia-open-data.html`): `FIAOpenDataDeserializer` in `quixstreams.models.serializers.fia_open_data`, with a "Renamed in v3.28.1" note; the former `MAStreamingDeserializer` import path still works and emits a `DeprecationWarning`; the old URL `advanced/ma-streaming-open-data.html` no longer resolves
* Renames the Serialization Formats section to FIA Open Data
* Updates Quix Streams API reference

**[Docs Release 2026-10-001 (15 Oct 2026)](https://github.com/quixio/quix-docs/pull/577)**

* Updates imported Quix Streams docs to v3.28.0
* Adds the MA Streaming Open Data page under Advanced: `MAStreamingDeserializer` decodes MA Streaming Open Data v1 packets (ATLAS / McLaren Applied telemetry) into flat rows for sample-bearing packets and tagged-union records for the rest, with packet-type and signal filtering, `build_table` projections, resolving `data_format_identifier` parameter names from `DataFormatDefinition` packets (seeded from the `Essentials.<datasource>` topic), custom OEM packet types and how to regenerate the bindings
* Adds an MA Streaming Open Data section to Serialization Formats (quickstart, filtering, the two output shapes, driving the filter from environment variables)
* Expands the Quix TS Data Lake Sink page for the Arrow rewrite: column-wise Arrow writes (NULL instead of NaN for omitted fields, no stray `__index_level_0__` column), the table's registered location taking precedence over the configured prefix, per-topic source registration (`GET /tables/{name}/sources`), `stats_columns` recorded on the table, and the query API notification (`query_api_url`, `query_api_auth_token`)
* Updates Quix Streams API reference

**[Docs Release 2026-09-002 (30 Sep 2026)](https://github.com/quixio/quix-docs/pull/573)**

* Updates imported Quix Streams docs to v3.27.0
* Adds session windows to Windowing: `session_window()` groups each key's events into sessions separated by an inactivity gap, with both closing strategies (`.final("key")` / `.final("partition")`), `.current()` and `on_late`
* Adds the `join_lookup` grace period for late configuration to Joins: `LookupBuffer(grace_ms=..., is_resolved=...)` holds a record until its configuration arrives, or resolves it through `on_timeout` at the deadline
* Adds the MySQL CDC Lite Source connector page (streaming-only binlog change capture, `pip install quixstreams[mysql]`)
* Adds four Quix Streams connector pages to the Quix Connectors nav: MySQL CDC Lite Source, plus MQTT Source, Quix TS Data Lake Sink and Stream Timeout Tracker, which were published but not linked
* Updates Quix Streams API reference

**[Docs Release 2026-09-001 (14 Sep 2026)](https://github.com/quixio/quix-docs/pull/565)**

* Updates imported Quix Streams docs to v3.26.0
* Adds a State TTL cookbook page with practical per-write expiry patterns (dedup filter, short-lived lookup cache, rolling counter, keep-alive refresh, emit-on-toggle-or-expiry, status-encoded-in-key with `group_by`)
* Expands Stateful Processing with the guide to enabling TTL on an existing populated store: `legacy_records_ttl`, the decision table at the first TTL write, which clock migrated records expire against, mixed-version consumer groups and rollback, and what the logs show during a backfill
* Documents the TTL operator levers (`ttl_changelog_tombstones`, `ttl_rollback`, `ttl_force_flip`, `max_evictions_per_flush`, `legacy_backfill_chunk_size`) and the RocksDB block cache (`block_cache_size`)
* Adds the Quix TS Data Lake sink query-performance parameters: virtual partition columns (a `~` prefix in `hive_columns`), per-file column statistics (`stats_columns`), `sort_column`, and Parquet row-group sizing (`row_group_rows`)
* Adds PostgreSQL sink `on_conflict_do_nothing` for dropping duplicate or replayed rows at the database instead of raising
* Updates Quix Streams API reference

**[Docs Release 2026-06-002 (12 Jun 2026)](https://github.com/quixio/quix-docs/pull/554)**

* Updates imported Quix Streams docs to v3.24.0
* Adds state TTL guide to Stateful Processing (`state.set(..., ttl=...)` per-entry expiration, activation semantics, troubleshooting)
* Adds docs for automatic state recovery when the committed source offset expires (new `Application` options `auto_recover_from_source_offset_out_of_range` and `state_recovery_offset_reset`)
* Adds Quix TS Data Lake sink connector page, including the new per-stream timeout trigger
* Adds Stream Timeout Tracker reference page
* Updates configuration reference for the new state-recovery options

**[Docs Release 2026-06-001 (3 Jun 2026)](https://github.com/quixio/quix-docs/pull/551)**

* Updates imported Quix Streams docs to v3.23.7
* Adds `verify_ssl` option to InfluxDB v3 sink docs
* Documentation cleanup across processing, windowing, joins, group-by, and configuration pages (typo fixes, corrected examples, clearer explanations)
* Updates Quix Streams API reference

**[Docs Release 2024-05-008 (28 May 2024)](https://github.com/quixio/quix-docs/pull/358)**

* Updates CLI Overview text
* Updates CLI Quickstart
* Removes build a pipeline tutorial for CLI as duplicated new CLI Quickstart
* Updates Quix Quickstart to be a Cloud Quickstart
* Updates Quix Tour and rename to Quix Cloud Tour
* Adds new Vector Databases section

**[Docs Release 2024-05-007 (22 May 2024)](https://github.com/quixio/quix-docs/pull/354)**

* Adds artificial intelligence
* Removes references to binary data in APIs and SDK
* Remove cloud option on welcome page to force local-first approach
* Remove "Try for free" button to force local-first approach
* Make sure instructions on installing Quix Streams are more prominently displayed
* Adds docs page on installing Quix Streams in Quix Cloud

**[Docs Release 2024-05-006 (20 May 2024)](https://github.com/quixio/quix-docs/pull/347)**

* Adds Redis and Postgres to Integrations section
* Adds info on how to deal with broker address error
* Twilio connector no longer available
* Data and streaming services option has been removed for new users
* Updates CLI template tutorial to use new `quix local pipeline up/down` commands

**[Docs Release 2024-05-005 (16 May 2024)](https://github.com/quixio/quix-docs/pull/339)**

* Update changelog
* Fix tip box rendering in Aiven docs
* Update CLI commands as `quix local deploy` replaced by `quix local pipeline`
* Add preprequisites to make sure users have both CLI and Quix Streams installed and updated
* Change Quix Streams minimum version in examples to 2.4.2
* Move CLI Quickstart to CLI section of docs

**[Docs Release 2024-05-004 (14 May 2024)](https://github.com/quixio/quix-docs/pull/334)**

* Update to writing style guide
* Warning banners for tutorials
* Warning banners for CLI
* Improvements to CLI template tutorial

**[Docs Release 2024-05-003 (10 May 2024)](https://github.com/quixio/quix-docs/pull/327)**

* Adds metadata to docs pages for partner tech
* Adds docs on handling large messages through compression
* Adds docs page on using Quix CLI with GitHub Actions
* Adds danger banner to *every* page in **outdated** tutorials
* Fixes build script issue with `mshicks` GitHub Action

**[Docs Release 2024-05-002 (03 May 2024)](https://github.com/quixio/quix-docs/pull/315)**

* Slight change to nav order: put Quix Streams at higher level than CLI
* Rename Tutorial to Quickstart in "Get started" section
* Expand streaming concepts section
* Note that reducing partitions not possible without recreating the topic

**[Docs Release 2024-05-001 (01 May 2024)](https://github.com/quixio/quix-docs/pull/312)**

* Update docs on how to deploy an application to include "latest and pinned" version feature. Also includes updated screenshots, tips, and using the Quix CLI.

**[Docs Release 2024-04-003 (30 Apr 2024)](https://github.com/quixio/quix-docs/pull/310)**

* Adds docs on opening service ports
* Adds new tutorial for Quix CLI
* Restructures Quix CLI material
* Updates Quix CLI reference guide

**[Docs Release 2024-04-002 (22 Apr 2024)](https://github.com/quixio/quix-docs/pull/305)**

* Update predictive maintenance tutorial and add back into sidebar
* Give Quix CLI its own section in the sidebar
* Improve social card
* Add extended CLI tutorial

**[Docs Release 2024-04-001 (09 Apr 2024)](https://github.com/quixio/quix-docs/pull/296)**

* Updates for latest version of Quix Streams
  * Update InfluxDB Quickstart and other docs as connectors moved to latest version of Quix Streams
* Use navigation sections
* Adds new Quix CLI tutorial
* Adds concepts section
* Restructure for command-line first approach
  * Move Quix Quickstart and Quix Tour to Cloud section
  * Move get started content to knowledge base
  * Adds new Install / Quickstart / Tutorial for Quix Streams on the command line

**[Docs Release 2024-03-005 (27 Mar 2024)](https://github.com/quixio/quix-docs/pull/290)**

* Update InfluxDB quickstart
* Update code examples to latest version of Quix Streams
* Replace Quix to JSON conversion with MessagePack to JSON
* Fix favicon (white background when not focused)
* Star us on GitHub now points to Quix Streams, not docs repo, and opens in new tab
* Try for free opens in new tab
* Adds metadata title and description for overview topics

**[Docs Release 2024-03-004 (15 Mar 2024)](https://github.com/quixio/quix-docs/pull/285)**

* Simplify event detection and alerting tutorial and improve code
* Disabled old tutorials and tutorials based on templates that do not use Quix Streams v2
* Added InfluxDB migration guide
* Added Quix as Kapacitor replacement topic

**[Docs Release 2024-03-003 (07 Mar 2024)](https://github.com/quixio/quix-docs/pull/278)**

* Fixes various issues with the ingest data from CSV file page.

**[Docs Release 2024-03-002 (06 Mar 2024)](https://github.com/quixio/quix-docs/pull/275)**

* Adds Quix Cloud overview
* Adds "Why stream processing?" topic
* Adds "What is Kafka?" topic
* Remove Favicon background

**[Docs Release 2024-03-001 (04 Mar 2024)](https://github.com/quixio/quix-docs/pull/272)**

* Remove Quix Streams v0.5 docs
* Update Quickstart to use Quix Streams v2
* Update Quix Tour to use Quix Streams v2
* Update "integrate data" section to use Quix Streams v2
* Update state management topic for Quix Streams v2
* Move connectors to top level for greater visibility
* Move Quix Streams higher up the nav
* Add Migrate InfluxDB v2 to v3 tutorial
* Minor: update Glossary

**[Docs Release 2024-02-003 (19 Feb 2024)](https://github.com/quixio/quix-docs/pull/258)**

* Adds InfluxDB alerting tutorial
* New pages for clone project and fork project
* Update tutorials to reference clone project topic
* More SEO for "What is Quix?" topic
* Add alerting guide in InfluxDB section

**[Docs Release 2024-02-002 (13 Feb 2024)](https://github.com/quixio/quix-docs/pull/253)**

* Reworks InfluxDB quickstart - adds two transforms using Quix Streams v2
* Add topic on replacing Flux with Quix Streams v2
* Add brokers section to Integrations
* Updates brokers settings section in 'Create environment' topic, and interlinks with setup guides in Integrations
* Move InfluxDB content to database subsection
* Comment out tutorials not up-to-date or untested
* Rename some top-level TOC items for clarity, and group under 'Using Quix Cloud' (there will be another section for local development at a later stage)
* Comment out contribution guide as it's located in the docs repo anyway

**[Docs Release 2024-02-001 (7 Feb 2024)](https://github.com/quixio/quix-docs/pull/250)**

* Adds vectorization tutorial
* Updates copyright year
* SEO for Python stream processing
* Updated product changelog
* Fix broken banner image in Quix Streams v2 imported README

**[Docs Release 2023-12-001 (6 Dec 2023)](https://github.com/quixio/quix-docs/pull/232)**

* Adds tutorial for predictive maintenance project template

**[Docs Release 2023-11-004 (28 Nov 2023)](https://github.com/quixio/quix-docs/pull/230)**

* Adds tutorial for clickstream project template
* Adds docs for both v0.5+ and v2.0+ of Quix Streams

**[Docs Release 2023-11-003 (17 Nov 2023)](https://github.com/quixio/quix-docs/pull/227)**

* Services now use quix.io, rather than quix.ai domain
* Adds product changelog (`CHANGELOG.md`)
* Adds internal docs processes document (`DOCS-INTERNAL.md`)
* For help, point users to Quix Community (Slack), not forum

**[Docs Release 2023-11-002 (09 Nov 2023)](https://github.com/quixio/quix-docs/pull/222)**

* Quix Streams docs point to `release/v0.5` branch
* Updates ISO status
* Add project templates page
* Update tutorials landing page to emphasize project templates
* Updates product terminology usage
* Adds more redirects

**[Docs Release 2023-11-001 (07 Nov 2023)](https://github.com/quixio/quix-docs/pull/214)**

* New information architecture
* Removes redundant image files
* New directory structure
* Remove redundant content

**[Docs Release 2023-10-007 (30 Oct 2023)](https://github.com/quixio/quix-docs/pull/212)**

* Adds how-to on generating events from time series values

**[Docs Release 2023-10-006 (26 Oct 2023)](https://github.com/quixio/quix-docs/pull/210)**

* Updates broker settings
* Adds state management how-to

**[Docs Release 2023-10-005 (23 Oct 2023)](https://github.com/quixio/quix-docs/pull/207)**

* Adds videos to computer vision tutorial
* Tutorial branch should not be protected

**[Docs Release 2023-10-004 (19 Oct 2023)](https://github.com/quixio/quix-docs/pull/203)**

* Fixes social cards

**[Docs Release 2023-10-003 (18 Oct 2023)](https://github.com/quixio/quix-docs/pull/199)**

* Adds improved social card design
* Adds create environment how-to
* Updates computer vision tutorial
* Updates chat sentiment analysis tutorial

**[Docs Release 2023-10-002 (13 Oct 2023)](https://github.com/quixio/quix-docs/pull/195)**

* Simplify landing page
* Simplify tutorials landing page
* Rename tutorial to match template projects
* Minor fixes (links, formatting)

**[Docs Release 2023-10-001 (11 Oct 2023)](https://github.com/quixio/quix-docs/pull/192)**

* Restructure API section to remove duplicated content
* Clean up / update Streaming Reader and Streaming Writer API docs
* Tweaks to landing page
* Call out to Redpanda and Confluent Cloud from tech used sections

**[Docs Release 2023-09-002 (29 Sep 2023)](https://github.com/quixio/quix-docs/pull/189)**

* Bug fixes and updates to image processing and sentiment analysis tutorials
* Add ungated experiences to docs landing pages
* Make Quickstart higher on navbar
* General updates and fixes

**[Docs Release 2023-09-001 (26 Sep 2023)](https://github.com/quixio/quix-docs/pull/187)**

* **Significant updates** and additions for new workflow
* "Changes" topic contains summary of recent significant changes
* Image processing tutorial update
* Sentiment analysis tutorials update
* Updated glossary
* New how-tos
* "What is Quix?" significant update

**[Docs Release 2023-07-002 (10 Jul 2023)](https://github.com/quixio/quix-docs/pull/182)**                                                                                                                                             

* Updates and fixes image processing tutorial
* Fixes footer issue that occurred when viewing short content
* Adds a Confluent Cloud how to

**[Docs Release 2023-07-001 (04 Jul 2023)](https://github.com/quixio/quix-docs/pull/177)**                                                                                                                                             

* Adds MATLAB and Simulink tutorial

**[Docs Release 2023-06-003 (30 Jun 2023)](https://github.com/quixio/quix-docs/pull/176)**                                                                                                                                             

* Adds copy code button
* Adds new Quickstart
* Adds new Quix Tour
* Adds new How-To for ingesting CSV
* Updated "How to connect to Quix" and renamed it to "Ingest data".
* SDK Token is now streaming token
* Updated landing page
* Turns "Definitions" into a Glossary
* Other minor improvements

**[Docs Release 2023-06-002 (12 Jun 2023)](https://github.com/quixio/quix-docs/pull/172)**                                                                                                                                             

* Add custom `dockerfile` for event detection tutorial
* Add "view in GitHub" feature
* Add/fix PostHog support
* Add/fix HotJar support
* Add page feedback
* Remove legacy files (Helm folder)
* Update MLOps topic, and add to TOC

**[Docs Release 2023-06-001 (01 Jun 2023)](https://github.com/quixio/quix-docs/pull/164)**                                                                                                                                             
                                                                                                                                                                                                                                       
* Update landing page                                                                                                                                                                                                                  
* Update tutorials landing page                                                                                                                                                                                                        
* Docs now point at forum rather than Slack                                                                                                                                                                                            
* Update copyright year                                                                                                                                                                                                                
* Update event detection tutorial                                                                                                                                                                                                      
* Add PostHog cookie                                                                                                                                                                                                                   
* Adds cookie management link in footer 

**[Docs Release 2023-05-004 (23 May 2023)](https://github.com/quixio/quix-docs/pull/158)**

* Real-time Machine Learning (ML) pipelines tutorial.
* Real-time Machine Learning (ML) predictions tutorial.
* Updated security policy.
* Other small updates and fixes.

**[Docs Release 2023-05-003 (19 May 2023)](https://github.com/quixio/quix-docs/pull/156)**

* Adds code to support PostHog metrics.

**[Docs Release 2023-05-002 (19 May 2023)](https://github.com/quixio/quix-docs/pull/154)**

* General small fixes and updates.

**[Docs Release 2023-05-001 (16 May 2023)](https://github.com/quixio/quix-docs/pull/149)**

* Fixed "What is Quix?" link on landing page.

**[Docs Release 2023-04-003 (10 May 2023)](https://github.com/quixio/quix-docs/pull/140)**

* Rewrite "What is Quix?".
* Change Library Items to Code Samples.
* Improvements to Contribution Guides.

**[Docs Release 2023-04-002 (20 April 2023)](https://github.com/quixio/quix-docs/pull/131)**

* Pointing to quix-samples instead of quix-library.
* Pointing to Quix Companion App instead of Quix Tracker.

**[Docs Release 2023-04-001 (12 April 2023)](https://github.com/quixio/quix-docs/pull/126)**

* Redirect from docs.quix.io -> quix.io/docs.
* Link Fixes.
* Added social metadata plugin.
* Connector pages that reference images will now have the images displayed.
* Many updates and fixes to QuixStreams and Platform docs.








