# Potential Duplicate Issues Report

**Generated:** 2026-12-12 04:14:54
**Glitchtip Instance:** glitchtip.devshift.net
**Organization:** ccx
**Similarity Threshold:** 65%
**Analysis Scope:** Unresolved issues only

---

## Executive Summary

| Metric | Value |
|--------|-------|
| Projects with duplicates | 10 |
| Total duplicate groups | 22 |
| Total issues in groups | 101 |
| Total events affected | 0 |

---

## Table of Contents

- [ccx-notification-service](#ccx-notification-service) - 3 groups, 6 issues
- [ccx-notification-writer](#ccx-notification-writer) - 1 groups, 3 issues
- [ccx-upgrades-data-eng](#ccx-upgrades-data-eng) - 3 groups, 8 issues
- [dvo-writer](#dvo-writer) - 3 groups, 10 issues
- [insights-results-aggregator](#insights-results-aggregator) - 2 groups, 12 issues
- [insights-results-aggregator-db-writer](#insights-results-aggregator-db-writer) - 3 groups, 11 issues
- [parquet-factory](#parquet-factory) - 2 groups, 4 issues
- [rules-processing](#rules-processing) - 1 groups, 4 issues
- [rules-uploader](#rules-uploader) - 1 groups, 33 issues
- [valkey-writer](#valkey-writer) - 3 groups, 10 issues

---

## ccx-notification-service

**Duplicate Groups:** 3
**Issues in Groups:** 6
**Total Events:** 0

### 🟢 LOW: Error: dial tcp ...: connect: connection timed out

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4408130 | 2,563 | Error: read tcp 10.131.1.230:47006->10.0.216.215:5432: re... | [View](https://glitchtip.devshift.net/ccx/issues/4408130) |
| #4852265 | 132 | Error: dial tcp 10.0.216.215:5432: connect: connection ti... | [View](https://glitchtip.devshift.net/ccx/issues/4852265) |

**Recommendation:** Consider merging into [#4408130](https://glitchtip.devshift.net/ccx/issues/4408130) (highest event count)

---

### 🟢 LOW: Error: kafka server: Tried to send a message to a replica that is not the leader for some partition…

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4793836 | 4 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793836) |
| #4793833 | 4 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793833) |

**Recommendation:** Consider merging into [#4793836](https://glitchtip.devshift.net/ccx/issues/4793836) (highest event count)

---

### 🟢 LOW: Couldn't initialize Kafka producer with the provided config.

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4619510 | 153 | Couldn't initialize Service Log producer with the provide... | [View](https://glitchtip.devshift.net/ccx/issues/4619510) |
| #4933130 | 20 | Couldn't initialize Kafka producer with the provided config. | [View](https://glitchtip.devshift.net/ccx/issues/4933130) |

**Recommendation:** Consider merging into [#4619510](https://glitchtip.devshift.net/ccx/issues/4619510) (highest event count)

---

## ccx-notification-writer

**Duplicate Groups:** 1
**Issues in Groups:** 3
**Total Events:** 0

### 🟢 LOW: kafka: error while consuming ccx.ocp.results/0: EOF

**Issues:** 3 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4881799 | 5 | kafka: error while consuming ccx.ocp.results/0: EOF | [View](https://glitchtip.devshift.net/ccx/issues/4881799) |
| #4794006 | 10 | kafka: error while consuming ccx.ocp.results/0: dial tcp ... | [View](https://glitchtip.devshift.net/ccx/issues/4794006) |
| #5006572 | 5 | kafka: error while consuming ccx.ocp.results/0: dial tcp ... | [View](https://glitchtip.devshift.net/ccx/issues/5006572) |

**Recommendation:** Consider merging into [#4881799](https://glitchtip.devshift.net/ccx/issues/4881799) (highest event count)

---

## ccx-upgrades-data-eng

**Duplicate Groups:** 3
**Issues in Groups:** 8
**Total Events:** 0

### 🟢 LOW: Unable to update SSO token: Error refreshing the token: (unauthorized_client) Invalid client or Inv…

**Issues:** 4 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4989244 | 169 | Unable to update SSO token: Error refreshing the token:
(... | [View](https://glitchtip.devshift.net/ccx/issues/4989244) |
| #4989245 | 83 | Unable to update SSO token: Error refreshing the token:
(... | [View](https://glitchtip.devshift.net/ccx/issues/4989245) |
| #4989223 | 261 | Unable to update SSO token: Error refreshing the token:
(... | [View](https://glitchtip.devshift.net/ccx/issues/4989223) |
| #4989224 | 168 | Unable to update SSO token: Error refreshing the token:
(... | [View](https://glitchtip.devshift.net/ccx/issues/4989224) |

**Recommendation:** Consider merging into [#4989244](https://glitchtip.devshift.net/ccx/issues/4989244) (highest event count)

---

### 🟢 LOW: TokenError: Error refreshing the token:

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4462503 | 30 | TokenError: Error refreshing the token: | [View](https://glitchtip.devshift.net/ccx/issues/4462503) |
| #4904816 | 1 | TokenError: Error refreshing the token: | [View](https://glitchtip.devshift.net/ccx/issues/4904816) |

**Recommendation:** Consider merging into [#4462503](https://glitchtip.devshift.net/ccx/issues/4462503) (highest event count)

---

### 🟢 LOW: ConnectionError: HTTPConnectionPool(host='ccx-upgrades-inference-svc', port=8000): Max retries exce…

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4693164 | 33 | ConnectionError: HTTPConnectionPool(host='ccx-upgrades-in... | [View](https://glitchtip.devshift.net/ccx/issues/4693164) |
| #4693160 | 20 | ConnectionError: HTTPConnectionPool(host='ccx-upgrades-in... | [View](https://glitchtip.devshift.net/ccx/issues/4693160) |

**Recommendation:** Consider merging into [#4693164](https://glitchtip.devshift.net/ccx/issues/4693164) (highest event count)

---

## dvo-writer

**Duplicate Groups:** 3
**Issues in Groups:** 10
**Total Events:** 0

### 🟢 LOW: Error: kafka server: Tried to send a message to a replica that is not the leader for some partition…

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4793109 | 63 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793109) |
| #4793121 | 63 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793121) |

**Recommendation:** Consider merging into [#4793109](https://glitchtip.devshift.net/ccx/issues/4793109) (highest event count)

---

### 🟢 LOW: Error: sql: database is closed

**Issues:** 5 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4965657 | 9 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4965657) |
| #4976627 | 2 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4976627) |
| #4965656 | 8 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4965656) |
| #4887263 | 1 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4887263) |
| #4887264 | 1 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4887264) |

**Recommendation:** Consider merging into [#4965657](https://glitchtip.devshift.net/ccx/issues/4965657) (highest event count)

---

### 🟢 LOW: kafka: error while consuming ccx.dvo.results/0: EOF

**Issues:** 3 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4937434 | 10 | kafka: error while consuming ccx.dvo.results/0: dial tcp ... | [View](https://glitchtip.devshift.net/ccx/issues/4937434) |
| #5090592 | 1 | kafka: error while consuming ccx.dvo.results/0: kafka: br... | [View](https://glitchtip.devshift.net/ccx/issues/5090592) |
| #5073342 | 2 | kafka: error while consuming ccx.dvo.results/0: EOF | [View](https://glitchtip.devshift.net/ccx/issues/5073342) |

**Recommendation:** Consider merging into [#4937434](https://glitchtip.devshift.net/ccx/issues/4937434) (highest event count)

---

## insights-results-aggregator

**Duplicate Groups:** 2
**Issues in Groups:** 12
**Total Events:** 0

### 🟢 LOW: Error: pq: password authentication failed for user "postgres" (28P01)

**Issues:** 10 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4975049 | 2 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4975049) |
| #4974959 | 512 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4974959) |
| #4975050 | 2 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4975050) |
| #4974960 | 192 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4974960) |
| #4974997 | 13 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4974997) |
| #4974998 | 13 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4974998) |
| #4975000 | 2 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4975000) |
| #4974999 | 2 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4974999) |
| #4975051 | 4 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4975051) |
| #4974985 | 4 | Error: pq: password authentication failed for user "postg... | [View](https://glitchtip.devshift.net/ccx/issues/4974985) |

**Recommendation:** Consider merging into [#4975049](https://glitchtip.devshift.net/ccx/issues/4975049) (highest event count)

---

### 🟢 LOW: Error: sql: database is closed

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #5009306 | 1 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/5009306) |
| #4975762 | 1 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4975762) |

**Recommendation:** Consider merging into [#5009306](https://glitchtip.devshift.net/ccx/issues/5009306) (highest event count)

---

## insights-results-aggregator-db-writer

**Duplicate Groups:** 3
**Issues in Groups:** 11
**Total Events:** 0

### 🟢 LOW: Error: kafka server: Tried to send a message to a replica that is not the leader for some partition…

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4793110 | 54 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793110) |
| #4793116 | 55 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793116) |

**Recommendation:** Consider merging into [#4793110](https://glitchtip.devshift.net/ccx/issues/4793110) (highest event count)

---

### 🟢 LOW: Error: sql: database is closed

**Issues:** 6 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4293672 | 1,555 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4293672) |
| #4839684 | 74 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4839684) |
| #4127668 | 1,675 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4127668) |
| #4959747 | 2 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4959747) |
| #4768423 | 8 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4768423) |
| #4866428 | 2 | Error: sql: database is closed | [View](https://glitchtip.devshift.net/ccx/issues/4866428) |

**Recommendation:** Consider merging into [#4293672](https://glitchtip.devshift.net/ccx/issues/4293672) (highest event count)

---

### 🟢 LOW: kafka: error while consuming ccx.ocp.results/0: EOF

**Issues:** 3 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4938005 | 5 | kafka: error while consuming ccx.ocp.results/0: EOF | [View](https://glitchtip.devshift.net/ccx/issues/4938005) |
| #5006573 | 5 | kafka: error while consuming ccx.ocp.results/0: dial tcp ... | [View](https://glitchtip.devshift.net/ccx/issues/5006573) |
| #4794125 | 10 | kafka: error while consuming ccx.ocp.results/0: dial tcp ... | [View](https://glitchtip.devshift.net/ccx/issues/4794125) |

**Recommendation:** Consider merging into [#4938005](https://glitchtip.devshift.net/ccx/issues/4938005) (highest event count)

---

## parquet-factory

**Duplicate Groups:** 2
**Issues in Groups:** 4
**Total Events:** 0

### 🟢 LOW: Error: kafka server: Request was for a consumer group that is not coordinated by this broker

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4939109 | 20 | Error: kafka server: Request was for a consumer group tha... | [View](https://glitchtip.devshift.net/ccx/issues/4939109) |
| #4939113 | 20 | Error: kafka server: Request was for a consumer group tha... | [View](https://glitchtip.devshift.net/ccx/issues/4939113) |

**Recommendation:** Consider merging into [#4939109](https://glitchtip.devshift.net/ccx/issues/4939109) (highest event count)

---

### 🟢 LOW: Error: unexpected status code 503 while pushing to https://pushgateway.app-sre.devshift.net/metrics…

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4781142 | 3 | Error: unexpected status code 503 while pushing to https:... | [View](https://glitchtip.devshift.net/ccx/issues/4781142) |
| #4081087 | 190 | Error: unexpected status code 503 while pushing to https:... | [View](https://glitchtip.devshift.net/ccx/issues/4081087) |

**Recommendation:** Consider merging into [#4781142](https://glitchtip.devshift.net/ccx/issues/4781142) (highest event count)

---

## rules-processing

**Duplicate Groups:** 1
**Issues in Groups:** 4
**Total Events:** 0

### 🟢 LOW: Rule response make_fail(OPERATOR_ISSUE) exceeds the size limit of ... characters.

**Issues:** 4 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #5089300 | 1 | Rule response make_info(CLUSTER_STATUS_OVERVIEW_PODS) exc... | [View](https://glitchtip.devshift.net/ccx/issues/5089300) |
| #4847319 | 11 | Rule response make_fail(OPERATOR_ISSUE) exceeds the size ... | [View](https://glitchtip.devshift.net/ccx/issues/4847319) |
| #4927785 | 1 | Rule response make_fail(MACHINE_POOL_NOT_OK) exceeds the ... | [View](https://glitchtip.devshift.net/ccx/issues/4927785) |
| #4615774 | 6 | Rule response make_fail(CERTIFICATES_EXPIRING_SOON) excee... | [View](https://glitchtip.devshift.net/ccx/issues/4615774) |

**Recommendation:** Consider merging into [#5089300](https://glitchtip.devshift.net/ccx/issues/5089300) (highest event count)

---

## rules-uploader

**Duplicate Groups:** 1
**Issues in Groups:** 33
**Total Events:** 0

### 🟢 LOW: File /tmp/tmp9vm538td is not a tarfile (cluster_id=...); skipping …

**Issues:** 33 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #5089010 | 1 | File /tmp/tmp9vm538td is not a tarfile (cluster_id=e2b2d6... | [View](https://glitchtip.devshift.net/ccx/issues/5089010) |
| #5089009 | 1 | File /tmp/tmpceleooo_ is not a tarfile (cluster_id=893d36... | [View](https://glitchtip.devshift.net/ccx/issues/5089009) |
| #5089008 | 1 | File /tmp/tmpy6khvw9d is not a tarfile (cluster_id=09ba15... | [View](https://glitchtip.devshift.net/ccx/issues/5089008) |
| #5088995 | 1 | File /tmp/tmp43ocx2_g is not a tarfile (cluster_id=ea1eae... | [View](https://glitchtip.devshift.net/ccx/issues/5088995) |
| #5088990 | 1 | File /tmp/tmp4kjez2mq is not a tarfile (cluster_id=b6a84b... | [View](https://glitchtip.devshift.net/ccx/issues/5088990) |
| #5088965 | 1 | File /tmp/tmp0l6o4ihn is not a tarfile (cluster_id=3e0e27... | [View](https://glitchtip.devshift.net/ccx/issues/5088965) |
| #5088938 | 1 | File /tmp/tmptbxupzqw is not a tarfile (cluster_id=0a0ef8... | [View](https://glitchtip.devshift.net/ccx/issues/5088938) |
| #5088937 | 1 | File /tmp/tmpr4sug6lo is not a tarfile (cluster_id=8b21af... | [View](https://glitchtip.devshift.net/ccx/issues/5088937) |
| #5088885 | 1 | File /tmp/tmpy28ma8ze is not a tarfile (cluster_id=8f8a17... | [View](https://glitchtip.devshift.net/ccx/issues/5088885) |
| #5088884 | 1 | File /tmp/tmprbz1dahk is not a tarfile (cluster_id=4152de... | [View](https://glitchtip.devshift.net/ccx/issues/5088884) |
| #5088850 | 1 | File /tmp/tmptmk43kvz is not a tarfile (cluster_id=b5d504... | [View](https://glitchtip.devshift.net/ccx/issues/5088850) |
| #5088824 | 1 | File /tmp/tmpy7nhrxdg is not a tarfile (cluster_id=b9eb4b... | [View](https://glitchtip.devshift.net/ccx/issues/5088824) |
| #5088799 | 1 | File /tmp/tmp3vbjuuwl is not a tarfile (cluster_id=a14bd1... | [View](https://glitchtip.devshift.net/ccx/issues/5088799) |
| #5088797 | 1 | File /tmp/tmp1dox680q is not a tarfile (cluster_id=f0cc23... | [View](https://glitchtip.devshift.net/ccx/issues/5088797) |
| #5088796 | 1 | File /tmp/tmphigwe265 is not a tarfile (cluster_id=5d5892... | [View](https://glitchtip.devshift.net/ccx/issues/5088796) |
| #5088795 | 1 | File /tmp/tmpqp689tcf is not a tarfile (cluster_id=ee7d2b... | [View](https://glitchtip.devshift.net/ccx/issues/5088795) |
| #5088794 | 1 | File /tmp/tmp5ixmx_9t is not a tarfile (cluster_id=356d01... | [View](https://glitchtip.devshift.net/ccx/issues/5088794) |
| #5088793 | 1 | File /tmp/tmp4xi408lo is not a tarfile (cluster_id=8e49e2... | [View](https://glitchtip.devshift.net/ccx/issues/5088793) |
| #5088792 | 1 | File /tmp/tmp4m3qtgvd is not a tarfile (cluster_id=120080... | [View](https://glitchtip.devshift.net/ccx/issues/5088792) |
| #5088790 | 1 | File /tmp/tmpc1c1reey is not a tarfile (cluster_id=5d5892... | [View](https://glitchtip.devshift.net/ccx/issues/5088790) |
| #5088789 | 1 | File /tmp/tmp5f7ow2kt is not a tarfile (cluster_id=e50ddf... | [View](https://glitchtip.devshift.net/ccx/issues/5088789) |
| #5088788 | 1 | File /tmp/tmphcvee143 is not a tarfile (cluster_id=207b51... | [View](https://glitchtip.devshift.net/ccx/issues/5088788) |
| #5088787 | 1 | File /tmp/tmpeq6uu9ra is not a tarfile (cluster_id=e303ed... | [View](https://glitchtip.devshift.net/ccx/issues/5088787) |
| #5088773 | 1 | File /tmp/tmpcx8zrmdv is not a tarfile (cluster_id=207b51... | [View](https://glitchtip.devshift.net/ccx/issues/5088773) |
| #5088772 | 1 | File /tmp/tmp9nl9jra_ is not a tarfile (cluster_id=c8e397... | [View](https://glitchtip.devshift.net/ccx/issues/5088772) |
| #5088771 | 1 | File /tmp/tmp_pwtq00c is not a tarfile (cluster_id=7de1bc... | [View](https://glitchtip.devshift.net/ccx/issues/5088771) |
| #5088737 | 1 | File /tmp/tmp6wd912a_ is not a tarfile (cluster_id=4ec0f8... | [View](https://glitchtip.devshift.net/ccx/issues/5088737) |
| #5088725 | 1 | File /tmp/tmpamtyjmdp is not a tarfile (cluster_id=9fc92d... | [View](https://glitchtip.devshift.net/ccx/issues/5088725) |
| #5088724 | 1 | File /tmp/tmp6but4ldi is not a tarfile (cluster_id=300ea2... | [View](https://glitchtip.devshift.net/ccx/issues/5088724) |
| #5088723 | 1 | File /tmp/tmpmcw46l5y is not a tarfile (cluster_id=94be2d... | [View](https://glitchtip.devshift.net/ccx/issues/5088723) |
| #5088722 | 1 | File /tmp/tmpefkerycg is not a tarfile (cluster_id=1185a7... | [View](https://glitchtip.devshift.net/ccx/issues/5088722) |
| #5088721 | 1 | File /tmp/tmpksoq84n4 is not a tarfile (cluster_id=81f6ac... | [View](https://glitchtip.devshift.net/ccx/issues/5088721) |
| #5088720 | 1 | File /tmp/tmpq880_5n1 is not a tarfile (cluster_id=a2ef16... | [View](https://glitchtip.devshift.net/ccx/issues/5088720) |

**Recommendation:** Consider merging into [#5089010](https://glitchtip.devshift.net/ccx/issues/5089010) (highest event count)

---

## valkey-writer

**Duplicate Groups:** 3
**Issues in Groups:** 10
**Total Events:** 0

### 🟢 LOW: Error: kafka server: Tried to send a message to a replica that is not the leader for some partition…

**Issues:** 2 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #4793832 | 48 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793832) |
| #4793834 | 48 | Error: kafka server: Tried to send a message to a replica... | [View](https://glitchtip.devshift.net/ccx/issues/4793834) |

**Recommendation:** Consider merging into [#4793832](https://glitchtip.devshift.net/ccx/issues/4793832) (highest event count)

---

### 🟢 LOW: Error: i/o timeout

**Issues:** 3 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #5016466 | 2,574 | Error: i/o timeout | [View](https://glitchtip.devshift.net/ccx/issues/5016466) |
| #5016464 | 2,574 | Error: i/o timeout | [View](https://glitchtip.devshift.net/ccx/issues/5016464) |
| #5016465 | 2,574 | Error: i/o timeout | [View](https://glitchtip.devshift.net/ccx/issues/5016465) |

**Recommendation:** Consider merging into [#5016466](https://glitchtip.devshift.net/ccx/issues/5016466) (highest event count)

---

### 🟢 LOW: kafka: error while consuming ccx.ocp.results/0: EOF

**Issues:** 5 | **Total Events:** 0

| Issue ID | Events | Title | Link |
|----------|--------|-------|------|
| #5073230 | 3 | kafka: error while consuming ccx.ocp.results/0: EOF | [View](https://glitchtip.devshift.net/ccx/issues/5073230) |
| #4793697 | 6 | kafka: error while consuming ccx.ocp.results/0: dial tcp ... | [View](https://glitchtip.devshift.net/ccx/issues/4793697) |
| #5090607 | 1 | kafka: error while consuming ccx.ocp.results/0: kafka ser... | [View](https://glitchtip.devshift.net/ccx/issues/5090607) |
| #4881803 | 7 | kafka: error while consuming ccx.ocp.results/0: dial tcp ... | [View](https://glitchtip.devshift.net/ccx/issues/4881803) |
| #5031646 | 1 | kafka: error while consuming ccx.ocp.results/0: kafka ser... | [View](https://glitchtip.devshift.net/ccx/issues/5031646) |

**Recommendation:** Consider merging into [#5073230](https://glitchtip.devshift.net/ccx/issues/5073230) (highest event count)

---
