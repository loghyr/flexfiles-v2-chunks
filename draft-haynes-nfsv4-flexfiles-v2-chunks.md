---
title: Chunk Substrate and Operations for the Flexible File Version 2 Layout
  Type
abbrev: Flexible File v2 Chunks
docname: draft-haynes-nfsv4-flexfiles-v2-chunks-latest
category: std
date: {DATE}
consensus: false
ipr: trust200902
area: Web and Internet Transport
workgroup: Network File System Version 4
keyword: Internet-Draft
stand_alone: true
pi:
- toc
- sortrefs
- symrefs
- docmapping
- comments
venue:
  group: Network File System Version 4
  type: Working Group
  mail: nfsv4@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nfsv4/
  github: loghyr/flexfiles-v2-chunks
author:
- ins: T. Haynes
  name: Thomas Haynes
  email: loghyr@gmail.com
  org: Hammerspace
normative:
  I-D.haynes-nfsv4-flexfiles-v2:
    title: Parallel NFS (pNFS) Flexible File Layout Version 2
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-10
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-10
    display: BASE
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    display: ENCODINGS
  I-D.haynes-nfsv4-flexfiles-v2-linux-md-raid:
    title: Linux md RAID Encoding
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-linux-md-raid-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-linux-md-raid-00
    display: LINUX-MD
  I-D.haynes-nfsv4-flexfiles-v2-mojette:
    title: Mojette Transform Encodings
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-mojette-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-mojette-00
    display: MOJETTE
  I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde:
    title: Reed-Solomon Vandermonde Encoding
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-rs-vandermonde-00
    display: RS
  I-D.haynes-nfsv4-flexfiles-v2-xor-parity:
    title: XOR Parity Encoding
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-xor-parity-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-xor-parity-00
    display: XOR
  I-D.haynes-nfsv4-trusted-stateids:
    title: pNFS Trusted Stateid Control Protocol
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-trusted-stateids-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-trusted-stateids-00
  RFC1813: null
  RFC4506: null
  RFC7861: null
  RFC7862: null
  RFC7863: null
  RFC8126: null
  RFC8434: null
  RFC8881: null
  RFC8949: null
  RFC9052: null
  RFC9053: null
  RFC9289: null
informative:
  BLAKE3-SPEC:
    title: 'BLAKE3: one function, fast everywhere'
    author:
    - name: J. O'Connor
    - name: J.-P. Aumasson
    - name: S. Neves
    - name: Z. Wilcox-O'Hearn
    date: January 2020
    target: https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf
  FIPS-180-4:
    title: Secure Hash Standard (SHS)
    author:
    - org: National Institute of Standards and Technology
    date: August 2015
    seriesinfo:
      NIST: FIPS PUB 180-4
    target: https://doi.org/10.6028/NIST.FIPS.180-4
  I-D.haynes-nfsv4-flexfiles-v2-requirements:
    title: Requirements and Rationale for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-requirements-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-requirements-00
    display: REQUIREMENTS
  IEEE802-3:
    title: IEEE Standard for Ethernet
    author:
    - org: IEEE
    date: 2022
    seriesinfo:
      IEEE: 802.3-2022
  ITU-V42:
    title: Error-correcting Procedures for DCEs Using Asynchronous-to-Synchronous
      Conversion
    author:
    - org: International Telecommunication Union
    date: March 2002
    seriesinfo:
      ITU-T: Recommendation V.42
  OPENZFS-FLETCHER4:
    title: 'OpenZFS On-Disk Format Specification, Section 2.2.4: Fletcher'
    author:
    - org: OpenZFS
    target: https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Checksums.html
    date: false
  RFC1950: null
  RFC2083: null
  RFC3720: null
  RFC4960: null
submissiontype: IETF

--- abstract

This document specifies the chunk substrate, consistency model, data operations, escrow operations, repair callback, and integrity mechanisms used by the Flexible File Version 2 Layout Type.
It is part of a family of specifications extending Parallel NFS
(pNFS), which separates metadata management from data access.

The consistency goal of the flexible file v2 layout is RAID
consistency across the shards that make up an encoded stripe, not
POSIX write ordering across arbitrary application writes.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

Parallel NFS (pNFS) separates file metadata management from data
access on storage devices. This document specifies the chunk substrate, consistency model, data operations, escrow operations, repair callback, and integrity mechanisms used by the Flexible File Version 2 Layout Type.

The consistency goal of the flexible file v2 layout is RAID
consistency across the shards that make up an encoded stripe, not
POSIX write ordering across arbitrary application writes.

The layout, device addressing, and trusted stateid binding are
specified in {{I-D.haynes-nfsv4-flexfiles-v2}}.

# Requirements Language

{::boilerplate bcp14-tagged}

# Definitions

block:

:  the application's view of file data.  A block is a unit of file
content as observed by an NFS client at the POSIX layer or by the
local file system.  A chunk's payload, after any decoding the client
performs, is presented to the application as one or more blocks.

shard:

:  the encoding's view.  A shard is a single piece of an encoded stripe
produced by an erasure-coding (or replication) transformation.  A
stripe of k data shards plus m parity shards is the unit an encoding
encodes and decodes.  The word "shard" only has meaning while the
encoding is reasoning about a stripe; once a shard is at rest on a data
server it is, by virtue of having been transmitted, the payload of a
chunk.

chunk:

:  the protocol's unit of file data on the wire, carrying an
envelope that distinguishes it from a block: a compare-and-swap
guard (chunk_guard4 -- atomicity, see {{sec-chunk_guard4}}), a
checksum (per-chunk integrity), a provenance identifier
(chunk_owner4, see {{sec-chunk_owner4}}), a lifecycle state
(PENDING / FINALIZED / COMMITTED via the chunk state machine,
see {{sec-system-model-chunk-state}}), and per-chunk locking that
survives stateid revocation through lock escrow.  A chunk is the
addressable unit named in the CHUNK operations defined in this
document and durably persisted by a data server.  A chunk's
payload may be a block (mirrored layout) or a shard
(erasure-coded layout); the wire protocol does not distinguish.
The chunk size MAY differ from the size of the block or shard it
carries.  See {{sec-system-model-chunk-not-block}} for the
load-bearing role each envelope property plays in the protocol's
consistency story.

The three terms describe the same data at three different layers and
should be used accordingly.  The encoding transforms blocks into shards;
the wire protocol transmits shards as chunk payloads; the data server
persists chunks.  On read the path reverses.

A protocol-internal note: the chunk state machine
({{sec-system-model-chunk-state}}) and several CHUNK operations
refer to the per-chunk-offset state records as "blocks" (PENDING /
FINALIZED / COMMITTED / errored).  This is a finer-grained use of
the word, internal to the data server's chunk metadata, and should
not be confused with the application-layer "block" defined above.
Where ambiguity matters, this document writes "chunk-state block"
or relies on context (operation names, state names) to disambiguate.

compare-and-swap (CAS):

:  an atomic primitive from concurrent programming in which an
update is conditional on a prior observed value: the operation
succeeds only if the current value matches an expected prior value,
and otherwise fails so the caller can retry.  In this document, the
chunk_guard4 mechanism (see {{sec-chunk_guard4}}) implements CAS at
the chunk level; the "expected prior value" is the chunk_guard4 the
writer observed at read time, and the "fail" outcome is
NFS4ERR_CHUNK_GUARDED.

escrow (lock escrow, metadata-server escrow):

:  a state in which a chunk lock is held by the metadata server on
behalf of an as-yet-unselected future owner.  Escrow preserves
the lock-continuity invariant across two survivability
scenarios: (a) client failure while holding chunk locks
(client-revocation case: the locks are transferred to the
metadata server rather than dropped), and (b)
metadata-server-instance change (restart / HA failover: a new
incarnation reclaims the escrows the departing incarnation
installed).  The escrowed lock is marked on the wire by the
reserved cg_client_id value CHUNK_GUARD_CLIENT_ID_MDS (see
{{sec-chunk_guard_mds}}) and named by an escrow_id4
({{sec-escrow_id4}}).  A repair actor adopts an escrow via
CHUNK_LOCK with CHUNK_LOCK_FLAGS_ADOPT driven by
CB_CHUNK_REPAIR; a new metadata-server incarnation reclaims
outstanding escrows via CHUNK_ESCROW_TAKEOVER.  A
"metadata-server escrow owner" is the metadata server acting
in this placeholder role; "in escrow" describes a lock in this
state.  The full model is {{sec-system-model-escrow}}.

write hole:

:  A write hole is a data corruption scenario where either two clients
are trying to write to the same chunk or one client is overwriting an
existing chunk of data.

# Client-Side Erasure Coding

Erasure coding takes a data block and transforms it to a payload
to send to the data servers (see {{fig-encoding-data-block}}).  It
generates a metadata header and transformed block per data server.
The header is metadata information for the transformed block.  From
now on, the metadata is simply referred to as the header and the
transformed block as the chunk.  The payload of a data block is the
set of generated headers and chunks for that data block.

The chunk header carries four conceptual fields, each stored
on the data server with the chunk and carried on the wire by
every op that reads or writes the chunk.  This document does
not define a single XDR struct for the chunk header; instead
each op names the four fields directly, and the fields
appear on the wire under an op-specific prefix.

Guard:
:  an XDR chunk_guard4 (cg_gen_id, cg_client_id) pair
   maintained by the data server to serialize concurrent
   writers (see {{sec-chunk_guard4}}).  Each accepted
   CHUNK_WRITE advances the target chunk's guard, and readers
   observe the accepted guard on the read path.

Owner:
:  an XDR chunk_owner4 owner triple
   identifying the writer's cohort (see
   {{sec-chunk_owner4}}).  The owner is the identity that
   lifecycle operations (CHUNK_FINALIZE, CHUNK_COMMIT,
   CHUNK_ROLLBACK) address.

Payload identifier:
:  a writer-chosen uint32_t naming the chunk's position
   within the payload's shard array.  Unlike the guard and
   owner, the payload identifier is not a sub-struct with
   named fields; it is a bare scalar carried directly under
   an op-specific prefix on each op's wire arguments:
   cwa_payload_id on CHUNK_WRITE,
   cr_payload_id in the CHUNK_READ result
   ({{sec-CHUNK_READ}}), and cwra_payload_id on
   CHUNK_WRITE_REPAIR.  The
   value the three carry names the same conceptual header
   field; only the wire prefix differs across ops.

Checksum:
:  a checksum4 over the canonical header and payload representation
   defined in {{sec-checksum4}}. The request, stored generation, and
   read response use their respective representations. A request
   checksum is verified before the data server assigns the stored
   generation's guard and computes its stored checksum.

While the data block might have a length of 4kB, that does not
necessarily mean that the length of the chunk is 4kB.  That length
is determined by the erasure encoding type algorithm.  For example,
Reed Solomon might have 4kB chunks with the data integrity being
compromised by parity chunks.  Another example would be the Mojette
Transformation, which might have 1kB chunk lengths.

The payload contains redundancy which will allow the erasure
encoding type algorithm to repair chunks in the payload as it is
transformed back to a data block (see {{fig-decoding-db}}).

The protocol provides two levels of payload integrity, consumed at
different points in the read path:

Atomicity:
:  A payload is atomic when all of the chunks that belong
   to it carry the same chunk_guard4 value (see
   {{sec-chunk_guard4}}).  Atomicity alone does NOT imply the
   bytes are free of corruption; it means only that every chunk in
   the payload came from one write transaction.  A reader detects
   a non-atomic payload (a torn read across writes) when it
   assembles a payload and finds differing chunk_guard4 values
   across chunks.

Integrity:
:  A payload has integrity when it is atomic AND every
   contained chunk passes its checksum check.  Integrity is the
   precondition for returning the payload's data block to the
   application.

The separation matters because the two checks detect different
failure modes.  Atomicity detects protocol-level failures (racing
writers, partial writes, rollback windows); the checksum detects
byte-level corruption (network errors, media errors, software bugs
in the erasure transform).  Neither subsumes the other.

The two-level integrity model also reflects a deeper property of
distributed writes: last-writer-wins does not apply to a payload
spread across independent data servers.  The ordering of writes
arriving at one data server may differ from the ordering arriving
at another; the "last" write on one data server may well be the
"first" on another.  The chunk_guard4 CAS primitive (see
{{sec-chunk_guard4}}) resolves this by serializing concurrent
writers per chunk rather than by imposing a global order.

The erasure coding algorithm itself might not be sufficient to
detect all byte-level errors in the chunks.  The checksum checks
allow the data server to detect chunks with integrity issues; the
erasure decoding algorithm can then reconstruct the affected
chunks from the remaining integral chunks in the payload.

## Encoding a Data Block

~~~
                 +-------------+
                 | data block  |
                 +-------+-----+
                         |
                         |
   +---------------------+-------------------------------+
   |            Erasure Encoding (Transform Forward)     |
   +---+----------------------+---------------------+----+
       |                      |                     |
       |                      |                     |
   +-------------------+  +-------------------+  +-------------------+
   | HEADER            |..| HEADER            |..| HEADER            |
   +-------------------+  +-------------------+  +-------------------+
   | owner:            |..| owner:            |..| owner:            |
   |   co_cohort_id:42 |..|   co_cohort_id:42 |..|   co_cohort_id:42 |
   |   co_client_id: 6 |..|   co_client_id: 6 |..|   co_client_id: 6 |
   |   co_id       : 1 |..|   co_id       : 1 |..|   co_id       : 1 |
   | guard:            |..| guard:            |..| guard:            |
   |   cg_gen_id   : 3 |..|   cg_gen_id   : 3 |..|   cg_gen_id   : 3 |
   |   cg_client_id: 6 |..|   cg_client_id: 6 |..|   cg_client_id: 6 |
   | payload_id    : 0 |..| payload_id    : M |..| payload_id    : 5 |
   | checksum      :   |..| checksum      :   |..| checksum      :   |
   +-------------------+  +-------------------+  +-------------------+
   | CHUNK             |..| CHUNK             |..| CHUNK             |
   +-------------------+  +-------------------+  +-------------------+
   | data: ....        |..| data: ....        |..| data: ....        |
   +-------------------+  +-------------------+  +-------------------+
      Data Server 1          Data Server N          Data Server 6
~~~
{: #fig-encoding-data-block title="Encoding a Data Block" }

Each data block of the file resident in the client's cache of the
file will be encoded into N different payloads to be sent to the
data servers as shown in {{fig-encoding-data-block}}. The headers
in that figure are schematic stored-generation metadata after data
server acceptance. The request checksum uses the request representation
in {{sec-checksum4}}. As CHUNK_WRITE
(see {{sec-CHUNK_WRITE}}) can encode multiple write_chunk4 into a
single transaction, a more accurate description of a CHUNK_WRITE
is in {{fig-example-chunk-write-args}}.

~~~ art
  +------------------------------------+
  | CHUNK_WRITEargs                    |
  +------------------------------------+
  | cwa_stateid: 0                     |
  | cwa_offset: 1                      |
  | cwa_stable: FILE_SYNC4             |
  | cwa_cohort_id: 0x000000000000002a  |
  | cwa_client_id: 6                   |
  | cwa_co_ids:                        |
  |         [0]:  1                    |
  |         [1]:  2                    |
  |         [2]:  3                    |
  | cwa_payload_id: 0                  |
  | cwa_chunk_size  :  1048            |
  | cwa_checksums:                     |
  |         [0]:  0x32ef89             |
  |         [1]:  0x56fa89             |
  |         [2]:  0x7693af             |
  | cwa_chunks  :  ......              |
  +------------------------------------+
~~~
{: #fig-example-chunk-write-args title="Example of CHUNK_WRITE_args" }

This describes a 3 block write of data from an offset of 1 block
in the file.  All three chunks share cwa_cohort_id and
cwa_client_id, so the cohort identity is presented once; each
chunk's writer-chosen opaque co_id appears in the co-indexed
cwa_co_ids array (here the client chose 1, 2, 3, but any
distinct-per-cohort uint32_t values would be equally valid per
{{sec-chunk_owner4}}).  The data server can construct the cohort
record for the i'th chunk from cwa_chunks using cwa_payload_id,
cwa_cohort_id + cwa_client_id + `cwa_co_ids[i]`, and the i'th
checksum from cwa_checksums.  The cwa_chunks are sent together
as a byte stream to increase performance.

Assuming that there were no issues, {{fig-example-chunk-write-res}}
illustrates the results.  The payload sequence id is implicit in
the CHUNK_WRITEargs.

~~~ art
  +-------------------------------+
  | CHUNK_WRITEresok              |
  +-------------------------------+
  | cwr_count: 3                  |
  | cwr_committed: FILE_SYNC4     |
  | cwr_writeverf: 0xf1234abc     |
  | cwr_owners[0]:                |
  |        co_cohort_id: 0x2a     |
  |        co_client_id: 6        |
  |        co_id: 1               |
  | cwr_owners[1]:                |
  |        co_cohort_id: 0x2a     |
  |        co_client_id: 6        |
  |        co_id: 2               |
  | cwr_owners[2]:                |
  |        co_cohort_id: 0x2a     |
  |        co_client_id: 6        |
  |        co_id: 3               |
  +-------------------------------+
~~~
{: #fig-example-chunk-write-res title="Example of CHUNK_WRITE_res" }

### Worked Example: Calculating the CRC32

The examples in this section and in {{sec-checking-crc32}} use
CHECKSUM_ALG_CRC32. Other registered algorithms use the same
canonical input rules in {{sec-checksum4}}, with their registered
output lengths. Payload bytes are elided and checksum values are
illustrative, not test vectors.

~~~ art
  +--------------------------------------+
  | CANONICAL REQUEST HEADER             |
  +--------------------------------------+
  | cwg_check: TRUE                      |
  | expected guard:                      |
  |   cg_gen_id: 7                       |
  |   cg_client_id: 6                    |
  | owner: (0x2b, 6, 1)                  |
  | payload_id: 0                        |
  | effective_len: 1048                   |
  | cs_algorithm: CHECKSUM_ALG_CRC32       |
  | cs_value length: 4                   |
  | cs_value bytes: 0x00000000            |
  +--------------------------------------+
  | RAW PAYLOAD: ....                    |
  +--------------------------------------+
~~~
{: #fig-calc-before title="Request Checksum Before Calculation" }

The client constructs the request input in {{fig-calc-before}}
using the expected prior guard. It places the computed checksum
in `cwa_checksums[0]`. It does not predict the new stored guard.
The abbreviated CHUNK_WRITE in {{fig-calc-crc-after}} carries that
request checksum. The data server checks it and then computes its
stored checksum after assigning the new guard.

~~~ art
  +--------------------------------------+
  | CHUNK_WRITEargs                      |
  +--------------------------------------+
  | cwa_offset: 1                        |
  | cwa_cohort_id: 0x2b                   |
  | cwa_client_id: 6                      |
  | cwa_co_ids[0]: 1                     |
  | cwa_payload_id: 0                     |
  | cwa_guard.cwg_check: TRUE             |
  | cwa_guard.cwg_guard: (7, 6)           |
  | cwa_chunk_size: 1048                  |
  | cwa_checksums[0]: CRC32, 0x00021de8   |
  | cwa_chunks: ....                     |
  +--------------------------------------+
~~~
{: #fig-calc-crc-after title="CHUNK_WRITE Request Checksum" }

## Decoding a Data Block

~~~
    Data Server 1          Data Server N          Data Server 6
  +----------------+     +----------------+     +----------------+
  | HEADER         | ... | HEADER         | ... | HEADER         |
  +----------------+     +----------------+     +----------------+
  | guard:         | ... | guard:         | ... | guard:         |
  |   gen_id   : 3 | ... |   gen_id   : 3 | ... |   gen_id   : 3 |
  |   client_id: 6 | ... |   client_id: 6 | ... |   client_id: 6 |
  | payload_id : 0 | ... | payload_id : M | ... | payload_id : 5 |
  | crc32   :      | ... | crc32   :      | ... | crc32   :      |
  +----------------+     +----------------+     +----------------+
  | CHUNK          | ... | CHUNK          | ... | CHUNK          |
  +----------------+     +----------------+     +----------------+
  | data: ....     | ... | data: ....     | ... | data: ....     |
  +---+------------+     +--+-------------+     +-+--------------+
      |                     |                     |
      |                     |                     |
  +---+---------------------+---------------------+-----+
  |            Erasure Decoding (Transform Reverse)     |
  +---------------------+-------------------------------+
                        |
                        |
                +-------+-----+
                | data block  |
                +-------------+
~~~
{: #fig-decoding-db title="Decoding a Data Block" }

When reading chunks via a CHUNK_READ operation, the client will
decode them into data blocks as shown in {{fig-decoding-db}}.

At this time, the client could detect issues in the integrity of
the data.  The handling and repair are out of the scope of this
document and MUST be addressed in the document describing each
erasure encoding type.

### Worked Example: Checking the CRC32 {#sec-checking-crc32}

~~~ art
  +------------------------------------+
  | CHUNK_READresok                    |
  +------------------------------------+
  | crr_eof: false                     |
  | crr_chunks[0]:                     |
  |        cr_checksum: 0x3faddace     |
  |        cr_effective_len: 1048       |
  |        cr_guard: (8, 6)            |
  |        cr_payload_id: 0             |
  |        cr_owner:                   |
  |            co_cohort_id: 0x2b      |
  |            co_client_id: 6         |
  |            co_id       : 1         |
  |        cr_chunk  :  ......         |
  +------------------------------------+
~~~
{: #fig-example-chunk-read-crc title="CRC32 on the Wire" }

The client checks cr_checksum in {{fig-example-chunk-read-crc}}
using the response fields and payload, in the canonical order in
{{sec-checksum4}}. The data server has already checked the persisted
stored-generation checksum. The request and response checksum values
are independent because their headers differ.

~~~ art
  +--------------------------------------+
  | CANONICAL RESPONSE HEADER            |
  +--------------------------------------+
  | cr_guard: (8, 6)                     |
  | cr_owner: (0x2b, 6, 1)               |
  | cr_payload_id: 0                     |
  | cr_effective_len: 1048                |
  | cs_algorithm: CHECKSUM_ALG_CRC32       |
  | cs_value length: 4                   |
  | cs_value bytes: 0x00000000            |
  +--------------------------------------+
  | RAW PAYLOAD: ....                    |
  +--------------------------------------+
~~~
{: #fig-example-crc-checked title="Read Response Checksum Input" }

## Write Modes

There are three writing modes for erasure coding, aligned with
the three workload classes in {{Section 5 of I-D.haynes-nfsv4-flexfiles-v2-requirements}}.  The mode is
selected by the metadata server using FFV2_FLAGS_ONLY_ONE_WRITER
in the ffv2l_flags in the ffv2_layout4 (see {{Section 6.10 of I-D.haynes-nfsv4-flexfiles-v2}})
to inform the client whether it is the only writer to the file
or not, and by the client's own understanding of its workload
class when the flag is unset.

Single writer:
:  When FFV2_FLAGS_ONLY_ONE_WRITER is set, the client is the
only writer to the file.  CHUNK_WRITE with cwa_guard not set
can be used to write chunks.  There is no write contention,
but write holes can occur as the client overwrites old data.
The client does not need guarded writes, but it does need the
ability to rollback writes.  This mode corresponds to Use
Case 1 (single writer, multiple readers) in {{Section 5 of I-D.haynes-nfsv4-flexfiles-v2-requirements}}.

Concurrent writers with occasional contention:
:  When FFV2_FLAGS_ONLY_ONE_WRITER is not set, the client is
one of several possible concurrent writers.  CHUNK_WRITE
with cwa_guard set MUST be used to write chunks.  Write holes
can be caused by multiple clients writing to the same chunk,
so the client needs guarded writes to prevent overwrites and
also needs the ability to rollback writes.  Racing writers
that lose the chunk_guard4 CAS receive NFS4ERR_CHUNK_GUARDED
and retry with a refreshed guard.  This mode corresponds to
Use Case 2 (multiple writers without sustained contention) in
{{Section 5 of I-D.haynes-nfsv4-flexfiles-v2-requirements}}.

Concurrent writers on disjoint regions:
:  A specialization of the concurrent-writers mode above,
targeting Use Case 3 (multiple writers, disjoint regions --
the HPC checkpoint pattern) in {{Section 5 of I-D.haynes-nfsv4-flexfiles-v2-requirements}}.  The wire
primitives are the same as the concurrent-writers mode
(cwa_guard set, chunk_guard4 CAS), but the deployment relies
on block alignment to keep per-chunk contention rare despite a
high overall writer count.  Contention that does occur is
resolved via the deterministic tiebreaker rule defined in
{{sec-chunk_guard4}}, so racing writers get a stable winner
across the mirror set without additional round trips.


In both modes, clients MUST NOT overwrite payloads which already
contain non-atomicity.  This directly follows from {{sec-reading-chunks}}
and MUST be handled as discussed there.  Once atomicity in the
payload has been detected, the client can use those chunks as a
basis for read/modify/update.

CHUNK_WRITE is a two-pass operation in cooperation with
CHUNK_FINALIZE and CHUNK_ROLLBACK.  It writes new bytes into the chunk
and transitions the chunk to the PENDING state; the data
server is responsible for retaining the prior COMMITTED
content until the chunk reaches its next stable state.  While
a chunk is in PENDING or FINALIZED, a subsequent CHUNK_READ
does NOT observe the new content (visibility rules of
{{sec-system-model}} apply: PENDING and FINALIZED chunks are
not globally visible; CHUNK_READ returns only COMMITTED
content).

Concurrent CHUNK_WRITE against a PENDING or FINALIZED chunk is
regulated by chunk_guard4 ({{sec-chunk_guard4}}), not by an
implicit lock.  A racing writer whose guard check fails
receives NFS4ERR_CHUNK_GUARDED; an explicit CHUNK_LOCK holder is signaled by NFS4ERR_CHUNK_LOCKED.
No implicit chunk-write lock is acquired by CHUNK_WRITE.
A client that requires exclusive access to a chunk MUST
invoke CHUNK_LOCK explicitly ({{sec-CHUNK_LOCK}}).

If the CHUNK_WRITE results in a atomic data block, then the
client will send a CHUNK_FINALIZE in a subsequent compound to inform
the data server that the chunk is finalized and can be overwritten
by another CHUNK_WRITE.

If the CHUNK_WRITE results in an non-atomic data block, or if the
data server returns NFS4ERR_CHUNK_LOCKED, the client reports the
condition to the metadata server via LAYOUTERROR with an error code
of NFS4ERR_PAYLOAD_NOT_ATOMIC.

## Selecting the Repair Actor {#sec-repair-selection}

The repair topology involves three actors communicating along
distinct paths, as shown in {{fig-repair-topology}}.

~~~
     +-------------+      (1)         +-----------------+
     |  Reporting  | ---------------> |                 |
     |  client     |   LAYOUTERROR    | Metadata Server |
     |  (detects   |                  |                 |
     |  error)     |                  |                 |
     +-------------+                  +--------+--------+
                                               |
                                               | (2b)
                                               | CB_CHUNK_REPAIR
                                               | (RACE or SCRUB)
                                               v
     +-------------+      (4)         +-----------------+
     |  Repair     | ---------------> |  Data Servers   |
     |  actor      |   CHUNK ops      |  (mirror set    |
     |  (selected  |                  |  for affected   |
     |  per (2a),  |                  |  ranges)        |
     |  adopts     |                  |                 |
     |  lock (3))  |                  |                 |
     +-------------+                  +-----------------+

     (1)   Reporting client LAYOUTERRORs to the metadata server.
     (2a)  Metadata server selects a repair actor (may be a
           client -- possibly the reporting client -- a data
           server with the required repair capabilities, or a
           proxy server).
     (2b)  Metadata server escrows the chunk lock and issues
           CB_CHUNK_REPAIR to the selected repair actor.
     (3)   Repair actor adopts the lock and drives the repair.
     (4)   Repair actor issues CHUNK_LOCK_ADOPT, CHUNK_WRITE_REPAIR,
           CHUNK_FINALIZE, CHUNK_COMMIT, and CHUNK_REPAIRED against
           the mirror set.
~~~
{: #fig-repair-topology title="Repair topology"}

The metadata server is the authority that selects the repair
actor for a non-atomic payload.  The candidate set is any
client, any data server with the required client and repair
capabilities, or
the proxy server (in a proxy server deployment); the selection
is analogous to the way the metadata server assigns per-mirror
priority via ffv2ds_efficiency (see {{Section 9.1 of I-D.haynes-nfsv4-flexfiles-v2}}): the
protocol does not prescribe the selection algorithm, and each
deployment MAY tune its policy.

Implementations MAY consider factors such as:

- Whether a client holds an active write layout on the affected
  payload (the client most likely to hold surviving shards in
  cache).
- Whether a client has previously reported atomic shards to
  the metadata server via LAYOUTSTATS or a prior LAYOUTERROR.
- Whether the layout exposes a data server carrying
  FFV2_DS_FLAGS_REPAIR as a target for reconstructed shards.
- Network proximity, observed latency, or recent client load --
  the same class of information that informs ffv2ds_efficiency.

The selection algorithm is not normative.  What is normative is
that every client MUST be prepared to:

1.  Receive a repair request for a payload that the client does
    not have an outstanding write layout on, and did not write;
    and

2.  Continue its own workload after reporting
    NFS4ERR_PAYLOAD_NOT_ATOMIC without itself being selected
    to repair the payload it reported.

The metadata server signals the selected client via the
CB_CHUNK_REPAIR callback ({{sec-CB_CHUNK_REPAIR}}), which
identifies the file, the affected ranges (each with its own
triggering nfsstat4), and a wall-clock deadline.  A client that
receives CB_CHUNK_REPAIR for a file for which it does not
already hold a layout MUST acquire a layout via LAYOUTGET before
attempting the repair.

Operational expectations for CB_CHUNK_REPAIR:
CB_CHUNK_REPAIR is an exceptional path, triggered only by
concurrent writer races or data-server failures.  It is not a
steady-state operation and its frequency is a function of
racing-writer and data-server-failure rates in the deployment
rather than of normal client workload.  Implementations SHOULD
treat the CB_CHUNK_REPAIR handler as rare-path code and avoid
over-optimizing it.  Implementations SHOULD, however, provision
enough client-side compute to handle a repair transaction
without stalling their foreground I/O, because foreground
throughput during repair is the externally observable cost of
this callback.

## Repair Protocol: Normative vs. Informative

The selection algorithm is non-normative and deployment-tunable.
The externally-observable state transitions of the repair flow
are normative.  The line between the two is drawn at what
another party on the wire -- the metadata server, another
client, a reader -- can observe.  What no other party can see
(client-internal ordering, retry policy, whether to CHUNK_READ
first to confirm the failure) is left to implementations.

The following requirements are normative.  An implementation
that violates any of these can leak inconsistency or write-holes
into the cluster:

Final state flat:
:  Every shard in every range identified
   in a CB_CHUNK_REPAIR MUST reach either the COMMITTED state
   (repaired) or the EMPTY state (rolled back).  No shard is
   left in PENDING or FINALIZED indefinitely.

Lock before write:
:  The repair actor MUST adopt the
   lock on every affected range via CHUNK_LOCK with
   CHUNK_LOCK_FLAGS_ADOPT ({{sec-CHUNK_LOCK}}) before issuing
   any CHUNK_WRITE_REPAIR, CHUNK_ROLLBACK, or CHUNK_WRITE on a
   chunk in that range.  The lock on the affected chunks is
   held continuously from the failure that triggered
   CB_CHUNK_REPAIR through the adoption; at no point is the
   range unlocked.

Clear the errored state:
:  On the reconstruction path,
   the repair actor MUST issue CHUNK_REPAIRED after CHUNK_COMMIT.  Without it,
   readers continue to see holes regardless of on-disk state.

Release locks explicitly:
:  CHUNK_ROLLBACK does not
   release chunk locks.  On the rollback path the client MUST
   issue CHUNK_UNLOCK on each affected
   chunk.  A client that walks away without either completing
   CHUNK_REPAIRED or issuing CHUNK_UNLOCK holds the locks
   until lease expiry, blocking progress for other writers.

Deadline honored:
:  The client MUST drive every range to
   its final flat state before ccra_deadline, or MUST respond
   to the CB_CHUNK_REPAIR with NFS4ERR_DELAY (requesting an
   extension), NFS4ERR_ENCODING_NOT_SUPPORTED (declining), or
   NFS4ERR_PAYLOAD_LOST (declaring the data unrecoverable).
   A deadline that elapses without any of these leaves the
   metadata server free to re-select; the client MUST NOT
   continue repair-related CHUNK operations after the
   deadline without first re-verifying its layout and the
   chunk lock state.

Terminal return codes:
:  NFS4ERR_ENCODING_NOT_SUPPORTED
   MUST mean "decline; select another client."
   NFS4ERR_PAYLOAD_LOST MUST mean "the data is not
   recoverable; do not retry."  The metadata server relies on
   these to decide whether to re-issue.

The following aspects are informative / implementation-defined:

- Choice between the reconstruction path (CHUNK_WRITE_REPAIR)
  and the rollback path (CHUNK_ROLLBACK) on a given range.  The
  protocol MUST support both; the client MAY use either based
  on its local state and whether reconstruction is feasible
  from surviving shards.
- Ordering among multiple affected ranges in a single
  CB_CHUNK_REPAIR (parallel or serial).
- Whether to issue CHUNK_READ to confirm the failure mode
  before reconstructing.
- Retry policy on transient CHUNK_WRITE_REPAIR errors below the
  deadline cutoff.
- How the repair status is surfaced to local filesystem API
  callers.

## Carrying Out the Repair

With the normative framing above, the reconstruction path is:

1.  CHUNK_LOCK with CHUNK_LOCK_FLAGS_ADOPT on each affected
    range ({{sec-CHUNK_LOCK}}).

2.  CHUNK_WRITE_REPAIR with the
    reconstructed data for each non-atomic shard.  The
    client's chunk_owner4 on this and all subsequent operations
    is the one it presented in the CHUNK_LOCK ADOPT above;
    prior owners' generation ids are now historical.

3.  CHUNK_FINALIZE and CHUNK_COMMIT to persist the repaired shards.

4.  CHUNK_REPAIRED to clear the
    errored state.

The rollback path, when reconstruction is not possible:

1.  CHUNK_LOCK with CHUNK_LOCK_FLAGS_ADOPT on each affected
    range.

2.  CHUNK_ROLLBACK on each affected
    shard to restore the previously committed content.

3.  CHUNK_UNLOCK on each shard.

In both paths, the repair actor SHOULD target reconstructed
shards according to the following fallback order: first, any
data server in the layout carrying FFV2_DS_FLAGS_REPAIR; then
the data server that reported the failure (the one carrying the
failing shard at the range identified by ccr_offset and ccr_count
in the CB_CHUNK_REPAIR argument).  If neither is available, the
client MUST return NFS4ERR_PAYLOAD_LOST on the CB_CHUNK_REPAIR
response; the metadata server is then responsible for adding a
new REPAIR-flagged data server to the layout (drawn from its
out-of-band pool) and re-driving the repair.

### Single Writer Mode

In single writer mode, the metadata server sets FFV2_FLAGS_ONLY_ONE_WRITER
in ffv2l_flags, indicating that no other client holds a write layout for
the file.  The client sends CHUNK_WRITE with cwa_guard.cwg_check set to
FALSE, omitting the guard value.  Because only one writer is active,
there is no risk of two clients overwriting the same chunk concurrently.

The single writer write sequence is:

1. The client issues CHUNK_WRITE (cwa_guard.cwg_check = FALSE) for each
   shard.  The data server places the written block in the PENDING state
   and retains a copy of the previous block for rollback.

2. The client issues CHUNK_FINALIZE to advance the blocks from PENDING
   to FINALIZED, validating the per-block checksum.

3. The client issues CHUNK_COMMIT to advance the blocks from FINALIZED
   to COMMITTED, persisting the block metadata to stable storage.

If the client detects an error after CHUNK_WRITE but before CHUNK_FINALIZE
(e.g., a CRC mismatch on a subsequent CHUNK_READ), it issues CHUNK_ROLLBACK
to restore the previous block content.  CHUNK_ROLLBACK does not lock the
chunk; the next CHUNK_WRITE is permitted immediately.

### Repairing Single Writer Payloads

In single writer mode, non-atomic blocks arise from a client or data
server failure during a CHUNK_WRITE / CHUNK_FINALIZE sequence.  Because
no other writer is active, the original writer is the typical choice
for repair, but the metadata server MAY designate any client according
to the rules in {{sec-repair-selection}}.  A designated client that
did not originate the writes MUST follow the rollback path of that
section if it cannot reconstruct the payload from surviving shards.

The repair sequence when the selected client is the original writer is:

1. The repair actor issues CHUNK_READ to identify which blocks are in a
   failed state (PENDING with a CRC mismatch, or in the errored state
   set by a prior CHUNK_ERROR).

2. For each errored chunk, the repair actor reconstructs the correct
   data using the erasure coding algorithm from the surviving atomic
   chunks (treating each chunk's payload as a shard of the stripe).

3. The repair actor issues CHUNK_WRITE_REPAIR
   to write the reconstructed data.  CHUNK_WRITE_REPAIR bypasses the guard
   check and applies different data server policies (e.g., allowing writes
   to blocks in the errored state).

4. The repair actor issues CHUNK_FINALIZE and CHUNK_COMMIT to persist the
   repaired blocks.

5. The repair actor issues CHUNK_REPAIRED to
   clear the errored state and make the blocks available for normal reads.

### Transitioning from Single Writer Mode to Multiple Writer Mode {#sec-swm-to-mwm}

When a second writer requests a write layout for a file currently
covered by a single writer layout (FFV2_FLAGS_ONLY_ONE_WRITER set),
the metadata server recalls the existing layout before granting
the new request.  The sequence is:

1. The metadata server issues CB_LAYOUTRECALL to the single writer
   client.

2. The single writer client drains its outstanding I/O issued
   under the single writer assumption (CHUNK_WRITE with
   cwa_guard.cwg_check = FALSE).  Operations already underway
   complete under the layout that authorized them: CHUNK_FINALIZE
   and CHUNK_COMMIT proceed normally for blocks already written.

3. Once drained, the single writer client issues LAYOUTRETURN.

4. The metadata server grants the new writer a layout without
   FFV2_FLAGS_ONLY_ONE_WRITER set.  When the original writer next
   issues LAYOUTGET, it also receives a layout without the flag.
   Both clients then operate in multiple writer mode
   ({{sec-multi-writer}}), supplying cwa_guard.cwg_check = TRUE
   and a chunk_guard4 on every CHUNK_WRITE.

The transition uses standard NFSv4.1 layout recall semantics
({{Section 12.5.5 of RFC8881}}).  Drained single writer I/O does
not need to be re-issued under multiple writer rules; it
completed under the layout that authorized it.  If the
single writer client fails to return the layout within the
recall window, the metadata server escalates to layout
revocation ({{Section 12.5.5.2.1 of RFC8881}}); any single writer
writes that did not complete before revocation are repaired via
the multiple-writer repair path on subsequent access.

### Multiple Writer Mode {#sec-multi-writer}

In multiple writer mode, the metadata server does not set
FFV2_FLAGS_ONLY_ONE_WRITER, indicating that concurrent writers may hold
write layouts for the file.  The client sends CHUNK_WRITE with
cwa_guard.cwg_check set to TRUE, supplying the expected prior
chunk_guard4 in cwa_guard.cwg_guard so the data server can perform
per-chunk CAS.  The client obtains the expected prior chunk_guard4
by observing the chunk's current guard first: either cr_guard from
CHUNK_READ when the payload is also required,
or the corresponding chrr_guards entry from CHUNK_HEADER_READ when only the guard is needed.  The
write transaction is separately identified by the cohort pair
`(cwa_cohort_id, cwa_client_id)` supplied on the same CHUNK_WRITE.

The multiple writer write sequence is:

1. The client selects a unique cohort pair `(cwa_cohort_id,
   cwa_client_id)` for this transaction.  cwa_client_id is the client's
   layout-granted ffv2m_client_id (see {{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}); the
   cwa_cohort_id is a per-writer opaque identifier the client picks
   distinct per transaction.

2. The client issues CHUNK_WRITE (cwa_guard.cwg_check = TRUE) for each
   chunk.  The data server checks that no other client's chunk is in the
   PENDING state at this offset.  If another client's chunk is already
   pending, the data server returns NFS4ERR_CHUNK_LOCKED with the
   clr_owner field identifying the lock holder.

3. On NFS4ERR_CHUNK_LOCKED, the client MUST back off.  It issues
   CHUNK_ROLLBACK for any chunks it has already written in this
   transaction, then retries after a delay.

4. If all CHUNK_WRITEs succeed, the client issues CHUNK_FINALIZE and
   CHUNK_COMMIT as in single writer mode.

The cohort pair ensures that the chunks carrying the shards of an
atomic erasure-coded stripe all carry the same
`(co_cohort_id, co_client_id)`.  A reader that encounters chunks with
different cohort pairs knows the stripe is not yet atomic and MUST
either retry or report NFS4ERR_PAYLOAD_NOT_ATOMIC.

### Repairing Multiple Writer Payloads {#sec-repair-multi-writer}

In multiple writer mode, non-atomic chunks can arise from two sources:
a client failure leaving some chunks in PENDING state, or two clients
writing different data to the same chunk before one has committed.

The metadata server coordinates repair by designating a repair
client according to the rules in {{sec-repair-selection}}.  The
FFV2_DS_FLAGS_REPAIR flag, when present on a data server in the
layout, identifies the target data server into which reconstructed
shards should be written; it does not by itself identify the
repair actor.  The repair sequence is:

1. The repair actor issues CHUNK_LOCK on the
   affected block range of each data server.  If any lock attempt returns
   NFS4ERR_CHUNK_LOCKED, the repair actor records the existing lock
   holder's chunk_owner4 and proceeds; the lock holder's data is a
   candidate for the winning payload.

2. The repair actor issues CHUNK_READ on usable data servers to retrieve
   the current payload.  It examines the chunk_owner4 of each shard to
   identify a transaction whose available shards form an atomic set
   satisfying the encoding's reconstruction criterion. The actor
   retains original shard indices and checks common cohort/guard
   agreement; a systematic data position can be replaced by a usable
   parity position when that encoding permits reconstruction.

3. If such a reconstructible atomic set is found, that payload is
   the winner.  The repair actor issues
   CHUNK_WRITE_REPAIR to copy the winner's data to any data servers whose
   shard is non-atomic, followed by CHUNK_FINALIZE and CHUNK_COMMIT.

4. If no atomic set exists (all available payloads are partial), the
   repair actor selects one transaction's payload as authoritative
   (typically the one with the most complete set of shards, or the most
   recent cg_gen_id) and proceeds as above.

5. After the participating data servers carry atomic, finalized,
   committed data, the
   repair actor issues CHUNK_REPAIRED to clear the errored state and
   CHUNK_UNLOCK to release the locks acquired in step 1.

6. The repair actor reports success to the metadata server via
   LAYOUTRETURN.

### Transitioning from Multiple Writer Mode to Single Writer Mode {#sec-mwm-to-swm}

The reverse transition is optional.  When the metadata server
determines that only one writer holds a write layout for a file
(for example, because other writers' layouts have been returned or
their leases have expired), it MAY recall the remaining writer's
layout and grant a fresh layout with FFV2_FLAGS_ONLY_ONE_WRITER
set, restoring the single writer optimization.  The metadata
server MAY also leave the writer in multiple writer mode
indefinitely; single writer mode is an optimization, not a
correctness requirement.

The metadata server's choice of when to grant
FFV2_FLAGS_ONLY_ONE_WRITER is policy and is implementation-defined.
A metadata server that aggressively grants single writer mode and
then must recall it each time a second writer appears can produce
recall churn under workloads with irregular concurrent access:
each single writer to multiple writer transition costs a
CB_LAYOUTRECALL round trip and drain time for in-flight I/O.
Strategies to limit churn include withholding
FFV2_FLAGS_ONLY_ONE_WRITER until sustained single writer behavior
is observed, deferring the single writer grant after a recent
recall, or never granting single writer mode for files with a
history of concurrent access.

## Reading Chunks {#sec-reading-chunks}

The client reads chunks from the data file via CHUNK_READ.  The
number of chunks in the payload that need to be atomic depend
on both the Erasure Encoding Type and the level of protection selected.
If the client has enough atomic chunks in the payload, then it
can proceed to use them to build a data block.  If it does not have
enough atomic chunks in the payload, then it can either decide
to return a LAYOUTERROR of NFS4ERR_PAYLOAD_NOT_ATOMIC to the
metadata server or it can retry the CHUNK_READ until there are
enough atomic chunks in the payload.

As another client might be writing to the chunks as they are being
read, it is entirely possible to read the chunks while they are not
atomic.  As such, it might even be the non-atomic chunks
which contain the new data and a better action than building the
data block is to retry the CHUNK_READ to see if new chunks are
overwritten.

## Whole File Repair

Whole-file repair is the case in which too many data servers have
failed, or too many chunks have been lost, for the per-range repair
flow defined in {{sec-repair-selection}} to reconstruct the file in
place.  In this case the metadata server MUST either:

1.  Construct a new layout backed by replacement data servers and
    drive the reconstruction via the proxy server mechanism (a
    designated data server acts as the source of truth for client
    I/O during the transition, pushing reconstructed content to the
    replacement data servers in the background).  The proxy server mechanism also covers the non-repair cases where a file's layout
    must change while remaining available to clients -- policy-driven layout transitions, data server maintenance evacuation,
    administrative ingest, TLS coverage transition, and
    filehandle-backend migration.

2.  If the metadata server has no proxy server capable data server
    available, or the surviving shards are insufficient to
    reconstruct any portion of the file, terminate the affected
    byte ranges with NFS4ERR_PAYLOAD_LOST (see
    {{sec-NFS4ERR_PAYLOAD_LOST}}).

Implementations that do not support the proxy server mechanism can
still perform recovery for cases where per-range repair suffices,
using CB_CHUNK_REPAIR and the repair
client selection rules in {{sec-repair-selection}}.  Such
implementations will surface NFS4ERR_PAYLOAD_LOST on any failure
that exceeds per-range repair's reach, including the multi-data-server failure scenarios the proxy server mechanism is intended to
handle.

# Handling write holes

A write hole occurs when a client begins writing a stripe but does not
successfully write all k + m shards before a failure.  Some data servers
will hold new data while others still hold old data, producing an
non-atomic payload.

The CHUNK_WRITE / CHUNK_ROLLBACK mechanism addresses this.  When a client
issues CHUNK_WRITE, the data server retains a copy of the previous shard
and places the new data in the PENDING state.  If any shard write fails,
the client issues CHUNK_ROLLBACK to each data server that received a
CHUNK_WRITE, restoring the previous content.  The payload remains
atomic from the reader's perspective throughout, because PENDING
blocks carry the new chunk_guard4 value and CHUNK_READ returns the last
COMMITTED or FINALIZED block when a PENDING block exists.

A single-shard CHUNK_WRITE failure MAY alternatively be
handled by reporting the failure to the metadata server via
LAYOUTERROR and letting the metadata server initiate the
repair flow at {{sec-repair-selection}}.  The metadata server
adds a REPAIR-flagged replacement data server to the layout
(from its out-of-band pool) and drives reconstruction of the
missing shard.

In the multiple writer model, a write hole can also arise when two clients
are racing.  The chunk_guard4 value on each chunk identifies which
transaction wrote it.  A reader that finds chunks with different guard
values detects the non-atomicity and either retries (if a concurrent write
is still in progress) or reports NFS4ERR_PAYLOAD_NOT_ATOMIC to the
metadata server to trigger repair.

When CHUNK_ROLLBACK and repair are both unavailable, and the
payload cannot be reconstructed because too many shards have
been lost (for example, a catastrophic multi-data server failure
with no reachable replacement data servers), the repair flow
ultimately terminates with NFS4ERR_PAYLOAD_LOST; see
{{sec-NFS4ERR_PAYLOAD_LOST}}.

#  System Model and Correctness {#sec-system-model}

The design decisions in this document -- centralized coordination
through the metadata server, CAS semantics via chunk_guard4,
pessimistic lock escrow during repair, and erasure-coded reads
from any sufficient subset -- depart visibly from a classical
distributed-consensus protocol such as Paxos or Raft.  This
section states the system model those decisions rest on, the
consistency and progress guarantees the protocol provides under
that model, and how the protocol relates to (and when it relies
on) classical consensus.  It is intended as the correctness
framing for implementers and reviewers; the normative wire
behavior is defined in the preceding sections.

##  Wire Semantics vs Implementation {#sec-system-model-wire}

The protocol defines wire semantics, not data-server
implementation.  The operations introduced in
{{sec-new-ops}} (CHUNK_WRITE, CHUNK_FINALIZE, CHUNK_COMMIT,
CHUNK_ROLLBACK, CHUNK_LOCK / CHUNK_UNLOCK, CHUNK_READ,
CHUNK_REPAIRED, CHUNK_ERROR, CHUNK_HEADER_READ,
CHUNK_WRITE_REPAIR) together with the per-chunk state machine
({{sec-system-model-chunk-state}}) and the chunk_guard4 CAS
({{sec-chunk_guard4}}) are everything a peer observes.
The data server's internal representation of persistent state is
not exposed on the wire, and two data-server implementations
that satisfy the same wire semantics MAY differ arbitrarily in
their internal structure.

In particular, the protocol does NOT exchange:

-  which on-disk layout (log-structured, append-only,
   in-place-overwrite, external object store, key-value store,
   or any other) a data server uses to persist chunks;
-  whether a data server holds PENDING and FINALIZED chunks in
   a single blob or in distinct regions;
-  how a data server represents the CHUNK_LOCK table, the guard
   epoch, or the escrow owner;
-  whether a data server's chunk retention beyond COMMIT is
   implemented via shadow blocks, journals, reference counts,
   or copy-on-write.

This decoupling is deliberate.  It lets the protocol accommodate
future smart-data server designs -- including designs that integrate more
closely with storage back-ends that already provide atomic
replace, multi-version concurrency, or internal erasure coding --
without protocol revisions, provided the wire semantics are
preserved.  Conversely, a data server implementer is free to
pick the representation that best fits the underlying storage
stack without fear that some less common implementation choice
is disallowed.

The counterpart of this rule is that the wire is the entire
contract.  Any behavior a client relies on MUST be observable
via the operations listed above; any behavior that is not
observable (cache state, background scrubbing cadence,
internal retry ordering, on-disk layout) is implementation
detail and MUST NOT be depended upon.

##  Chunks Are Not Blocks {#sec-system-model-chunk-not-block}

The chunk is a protocol-level primitive distinct from a block.
Throughout this document, "block" refers to a byte range in the
file's address space (the application's view); "chunk" refers to
the addressable unit carried by the CHUNK operations, which
has an envelope that blocks do not.

A chunk carries five properties that a block does not:

Atomicity:

: the chunk_guard4 compare-and-swap guard ({{sec-chunk_guard4}})
  sequences concurrent writers and rejects torn-write attempts.
  Block I/O has no comparable primitive; concurrent block
  writes either serialize at the storage layer or interleave
  unpredictably.

Integrity:

: the checksum in each chunk header is computed over the header
  and payload and verified end-to-end on the read path
  ({{sec-CHUNK_READ}}).  Block I/O carries no integrity tag;
  data-corruption detection is delegated to the underlying
  storage medium or is absent.

Provenance:

: the chunk_owner4 ({{sec-chunk_owner4}}) records which
  transaction produced the chunk.  Block I/O carries no
  per-write provenance; a block's bytes have no
  protocol-visible producer.

Lifecycle state:

: a chunk progresses through PENDING -> FINALIZED -> COMMITTED
  via CHUNK_FINALIZE / CHUNK_COMMIT
  ({{sec-system-model-chunk-state}}).  Block I/O has no
  lifecycle states; a block is either present or absent.

Lock continuity across revocation:

: the chunk's lock ({{sec-CHUNK_LOCK}}) is transferred to the
  metadata server in escrow when a holder's stateid is revoked,
  and adopted by a repair actor via CHUNK_LOCK_FLAGS_ADOPT.
  Block I/O has no per-block locking and no continuity
  mechanism; client failure leaves any external lock
  indeterminate.

Each of these properties is load-bearing for some part of the
flexible file v2 layout's consistency story: the chunk_guard4
CAS underlies multi-writer correctness; the checksum underlies
end-to-end integrity; lock escrow underlies repair coordination
across stateid revocation; the state machine underlies the
PENDING / FINALIZED / COMMITTED distinction that enables
rollback and repair.  Removing any one of them would change
what the protocol can guarantee.

A protocol that exchanges file data as byte ranges with no
envelope -- whether described as "block I/O" or as "generic
data movement" -- is not interoperable with this specification's
CHUNK operations.  The CHUNK operations are not a byte-range
I/O protocol with optional integrity bolted on; they are a
chunk protocol in which the envelope is the primitive.

##  Actors and Roles {#sec-system-model-roles}

Three actors participate on behalf of any given file:

pNFS client:
:  Issues CHUNK operations to data servers over the data path;
   issues LAYOUTGET, LAYOUTRETURN, LAYOUTERROR, and SEQUENCE to
   the metadata server on the control path.  Authenticates to the
   metadata server via AUTH_SYS, RPCSEC_GSS, or TLS.  MAY be
   selected as a repair actor via CB_CHUNK_REPAIR.

Metadata server:
:  Is the sole coordinator for the file.  Grants, renews, and
   revokes layouts; issues TRUST_STATEID / REVOKE_STATEID /
   BULK_REVOKE_STATEID to trusted data servers, or uses the selected
   backend control protocol; selects
   the repair actor under the rules in
   {{sec-repair-selection}}; owns the reserved
   CHUNK_GUARD_CLIENT_ID_MDS escrow identity for in-flight repair.

Data server:
:  Persists chunks and enforces synthetic-credential file access,
   trusted grants, or the selected backend authorization, the per-chunk guard CAS (chunk_guard4), the per-chunk lock state
   (including the metadata-server escrow owner), and the chunk state machine
   (EMPTY / PENDING / FINALIZED / COMMITTED).  Has no
   coordinator role.  Has no knowledge of the erasure encoding type
   in use for any file: the erasure transform is performed
   entirely at the client, and the data server stores the
   resulting chunks without interpreting their contents.

An entity MAY simultaneously hold more than one of these roles
with respect to a given data server, using distinct clientids and
the sessions belonging to each role. A metadata server negotiates
EXCHGID4_FLAG_USE_PNFS_CONTROL for its control clientid with the
EXCHGID4_FLAG_USE_PNFS_DS server-role request (see
{{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}). Imported trusted stateid
operations also require EXCHGID4_FLAG_USE_TRUST_STATEID. On an
ordinary data-client identity requesting EXCHGID4_FLAG_USE_PNFS_DS
without the control-purpose bit, the same metadata server MAY
issue CHUNK operations as a data-path client under that role's
authorization rules. A data server MUST NOT assume that a metadata
server cannot also be its client. Control-purpose negotiation and
authenticated issuer authorization distinguish control operations;
the flag alone grants no authority. The same principal can perform
both roles through their separate clientids and sessions.

A data server MAY likewise act as a client of another data
server -- for example, when selected as the repair actor by an
metadata-server-directed CB_CHUNK_REPAIR.  Independent of the actor role,
any entity may operate as encoding-aware (issuing CHUNK
operations directly against data servers) or encoding-unaware
(operating through the proxy server mediated READ / WRITE path
described in the proxy server document).  Proxy-server registration
carries the encoding capability
explicitly; direct pNFS clients reveal their encoding posture
implicitly through the operations they issue.

The protocol does NOT mandate how a data server implements the
chunk state machine or stores PENDING chunks.  An implementation
MAY use per-client staging files, a single append-only instance
file with an index, a separate metadata-header file paired with
a blocks file, a log-structured store, or any other
representation that preserves the normative semantics (the
EMPTY / PENDING / FINALIZED / COMMITTED transitions, the
chunk_guard4 CAS, lock continuity across revocation, and the
integrity checks).  The choice is a data-server implementation
concern and is transparent to clients and the metadata server.

##  Failure Model {#sec-system-model-failures}

The protocol assumes:

Crash-stop:
:  Clients, metadata servers, and data servers fail by stopping.
   A restarted component rejoins the protocol with a fresh epoch
   and participates in the grace / reclaim path already defined
   in {{RFC8881}}.  Correct components do not exhibit arbitrary
   (Byzantine) behavior.

Fail-silent data servers:
:  Data servers report honestly about the state of the data they
   hold.  The protocol detects on-disk bit rot via checksum
   (see {{sec-CHUNK_WRITE}}) but does not defend against a data
   server that deliberately lies about whether a chunk is
   COMMITTED or what its contents are.  Byzantine data servers
   are explicitly outside the trust model; see
   {{sec-system-model-nongoals}}.

Authenticated writers and their own data:
:  An authenticated client may write arbitrary (even
   semantically-invalid) bytes into chunks it owns.  The checksum
   check detects transport corruption, not adversarial content.
   This matches the existing NFSv4 authorization model: once
   you have write access, you may write anything.

Network partitions:
:  The protocol is partition-tolerant at the cost of availability
   during the partition window.  A client partitioned from a
   data server recovers via LAYOUTERROR and may be issued a new
   layout (with a REPAIR-flagged replacement data server
   added by the metadata server; see
   {{sec-repair-selection}}).  A metadata server partitioned from a data
   server follows the selected coupling model's recovery rules.
   Trusted authorization loss follows {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}};
   loose access requires fencing and drain before recovery changes
   custody or admits conflicting access. An unreachable device stays
   excluded until safe reintroduction is possible.
   Message loss is bounded by RPC retransmit; eventual delivery
   is assumed once the partition heals.

   Split-brain scenarios (in which a partitioned minority of
   the data servers in a mirror set attempts to make progress
   independently of the majority) cannot drive non-atomic
   writes to COMMITTED state.  The chunk_guard4 CAS on each
   write requires the guard value from a successor chunk to
   strictly advance the guard value of its predecessor; on
   partition heal, any writes attempted on the minority side
   are detected by the majority because their guard values do
   not satisfy the CAS precondition, and those writes are
   discarded.  When reconciliation is impossible -- for example,
   the erasure coding has lost too many shards across both sides
   of the partition to reconstruct any single atomic
   generation -- the repair flow terminates with
   NFS4ERR_PAYLOAD_LOST (see {{sec-NFS4ERR_PAYLOAD_LOST}}),
   which is terminal for the affected ranges.

Authorization lifetime:
:  Trusted registrations obey the expiry and recovery requirements
   of the trusted stateid binding. Backend-only authorization obeys
   its control protocol. Loose coupling has no per-client registered
   data-stateid lease: metadata-server lease expiry triggers recovery
   at the metadata server, which MUST fence and drain obsolete data
   access before custody transfer or conflicting access. None of
   these events permits discarding unsettled chunk state.

##  Escrow Model {#sec-system-model-escrow}

Chunk locks ({{sec-CHUNK_LOCK}}) provide the
exclusion primitive that the chunk_guard4 CAS
({{sec-chunk_guard4}}) cannot: a client that needs to hold a
chunk against every other writer for the duration of a
multi-step operation (repair, migration, delta-write
coordination) acquires a CHUNK_LOCK.  Once acquired, the lock
is held on the data server's state, not on the metadata
server.  That creates two survivability problems the wire
protocol has to answer:

Client failure while holding locks:

: a failed client's data access is withdrawn through the selected
  coupling model. Loose coupling requires synthetic-credential
  fencing and the drain barrier in {{Section 4.2 of I-D.haynes-nfsv4-flexfiles-v2}};
  metadata-server lease expiry or layout recall alone does not
  notify the data server or withdraw that access.
  If its outstanding chunk locks were simply dropped, the
  locked chunks would become writable by any other client
  immediately -- mid-way through the operation the lost client
  was performing.  That would expose the chunk to concurrent
  writers before the operation completes, defeating the point
  of taking the lock.

Metadata-server instance change:

: in a highly-available deployment the metadata-server role
  can move from one physical host to another (restart, planned
  failover, unplanned failover).  If the departing incarnation
  had installed placeholder locks on the data server (see
  below), the arriving incarnation needs to reclaim them
  safely -- reclaim by identity, not by client-connection
  state, since the connection is gone -- and must
  simultaneously fence the departing incarnation so that a
  stale prior host resuming operation cannot double-manage the
  same escrows.

Both problems resolve to the same primitive: chunk locks CAN be
held by an owner other than the client that acquired them, and
OWNERSHIP CAN TRANSFER without releasing the lock.  The escrow
mechanism has three components:

Placeholder ownership:

: when a client's stateid is revoked while it holds chunk
  locks, the data server MUST NOT drop the locks.  Instead the
  locks transfer to the metadata server as a placeholder
  owner, identified on the wire by the reserved value
  CHUNK_GUARD_CLIENT_ID_MDS in cg_client_id
  ({{sec-chunk_guard_mds}}).  The chunk stays locked -- no
  concurrent writer can win a CAS against the placeholder --
  until a repair actor adopts the lock explicitly via
  CHUNK_LOCK_FLAGS_ADOPT ({{sec-CHUNK_LOCK}}) driven by
  CB_CHUNK_REPAIR.  This closes the
  lock-continuity gap across client failure.

Escrow identity:

: every placeholder-owned lock the metadata server installs on
  the data server carries an escrow_id4 ({{sec-escrow_id4}}),
  a 128-bit opaque identifier the metadata server chooses.
  escrow_id4 is what a repair actor names when adopting a
  specific escrow, what CHUNK_ESCROW_ENUMERATE returns to inventory
  outstanding escrows, and what CHUNK_ESCROW_RELEASE names when the metadata
  server retires an escrow explicitly.  Without a stable
  identity, cross-restart adoption and reclamation could not
  name what they were operating on.

Incarnation handoff:

: when the metadata-server role moves to a new host (restart,
  HA failover), the new incarnation reclaims escrows the old
  incarnation installed via CHUNK_ESCROW_TAKEOVER.  The TAKEOVER carries an
  incarnation-lease proof ({{sec-proof-profile}}) --
  cryptographic evidence that the caller is now the
  authoritative metadata-server incarnation -- which the data
  server verifies.  On acceptance, subsequent escrow
  operations from the prior incarnation are rejected with
  NFS4ERR_STALE_MDS_EPOCH ({{sec-NFS4ERR_STALE_MDS_EPOCH}}),
  fencing the departed instance.  Only one metadata-server
  incarnation is authoritative on any given data server at a
  time.

This mechanism does not support concurrent
multi-metadata-server management of the same file -- see the
single-metadata-server-per-file position in
{{sec-system-model-nongoals}}.  The escrow control plane
handles the metadata-server role moving between physical hosts
over time (via TAKEOVER), not multiple metadata servers acting
on the same escrow simultaneously.

Wire mechanics for the operations referenced here
(CHUNK_ESCROW_INSTALL,
CHUNK_ESCROW_RELEASE, CHUNK_ESCROW_ENUMERATE,
CHUNK_ESCROW_TAKEOVER, the incarnation-lease proof format, the
escrow_id4 XDR) live in the New NFSv4.2 Common Data
Structures and New NFSv4.2 Operations sections.

##  Chunk State Machine {#sec-system-model-chunk-state}

Each chunk on a data server occupies exactly one of four states.
The transitions below are the complete set; any implementation
of the data server's chunk state table MUST admit these
transitions and no others.

~~~
                            CHUNK_WRITE
                         (fresh cg_gen_id)
        +---------+ -------------------> +-------------+
        |  EMPTY  |                      |   PENDING   |
        +---------+ <------------------- +-------------+
             ^         CHUNK_ROLLBACK            |
             |        (discard PENDING)          |
             |                                   | CHUNK_FINALIZE
             |                                   |  (writer stops
             |                                   |   further writes)
             |                                   v
             |                            +-------------+
             |       CHUNK_ROLLBACK       |  FINALIZED  |
             |      (discard FINALIZED)   +-------------+
             |                                   |
             |                                   | CHUNK_COMMIT
             |                                   |  (make durable
             |                                   |   and globally
             |                                   |   visible)
             |                                   v
             |                            +-------------+
             +--------------------------> |  COMMITTED  |
                   CHUNK_ROLLBACK         +-------------+
                (only via repair;                 |
                 replaces with a newer            | CHUNK_WRITE with
                 COMMITTED generation             | a higher cg_gen_id
                 or discards per the              | begins a new
                 rollback invariant)              | PENDING successor;
                                                  | the prior COMMITTED
                                                  | is retained until
                                                  | its successor is
                                                  | COMMITTED (see the
                                                  v  rollback invariant
                                            (next PENDING
                                             against same chunk)
~~~
{: #fig-chunk-state-machine title="Chunk lifecycle on the data server"}

CHUNK_WRITE against a chunk already in PENDING from the same
writer with the same cg_gen_id is a self-transition on PENDING:
the data server replaces the PENDING payload in place and the
state does not change.  This case is not drawn in
{{fig-chunk-state-machine}} for clarity.

States:

EMPTY:
:  The chunk has no payload.  CHUNK_READ returns a zero-filled
   result; CHUNK_WRITE against an EMPTY chunk is the first write.

PENDING:
:  The chunk has payload accepted by CHUNK_WRITE but not yet
   finalized.  Not visible to CHUNK_READ (see
   {{sec-system-model-consistency}}).  Further CHUNK_WRITEs from
   the same writer MAY replace the payload in place (same
   cg_gen_id).

FINALIZED:
:  The writer has signalled via CHUNK_FINALIZE that it will send
   no more CHUNK_WRITEs for this generation.  Still not visible
   to CHUNK_READ, but a candidate for CHUNK_COMMIT.

COMMITTED:
:  The chunk is durable and globally visible.  Subsequent
   CHUNK_READs return this content until a newer COMMITTED
   generation replaces it.  A higher-generation PENDING successor
   MAY exist concurrently; the rollback invariant in
   {{sec-system-model-consistency}} requires the data server to
   retain the COMMITTED content while that successor exists.

Transitions are driven by the operations named on the arrows.
CHUNK_ROLLBACK against a COMMITTED chunk is used only on the
repair path (see {{sec-CHUNK_ROLLBACK}}) and replaces the chunk
with a newer COMMITTED generation chosen by the repair actor,
rather than returning the chunk to EMPTY.

{{fig-chunk-state-machine}} covers the lifecycle of a chunk's
payload but not the lock that may be held on it.  The lock has
its own state machine, shown in {{fig-chunk-lock-machine}}.

~~~
                        CHUNK_LOCK
                     (writer acquires)
      +----------+ ----------------> +-------------------+
      | UNLOCKED |                   | LOCKED by writer  |
      +----------+ <---------------- +-------------------+
           ^           CHUNK_UNLOCK            |
           |          (writer releases)        |
           |                                   | REVOKE_STATEID
           |                                   |  (metadata server
           |                                   |   invalidates writer
           |                                   |   stateid; lock
           |                                   |   transfers to
           |                                   |   metadata-server
           |                                   |   escrow)
           |                                   v
           |        CHUNK_UNLOCK     +-------------------+
           |       or CHUNK_REPAIRED |     LOCKED by     |
           |      (repair actor     |  metadata-server  |
           |       releases after    |      escrow       |
           |       repair completes) +-------------------+
           |                                   |
           |                                   | CHUNK_LOCK with
           |                                   | CHUNK_LOCK_FLAGS_ADOPT
           |                                   |  (repair actor
           |                                   |   adopts metadata-
           |                                   |   server escrow
           |                                   |   ownership per
           |                                   |   CB_CHUNK_REPAIR)
           |                                   v
           |                         +-------------------+
           +------------------------ | LOCKED by repair  |
                                     +-------------------+
~~~
{: #fig-chunk-lock-machine title="Chunk lock ownership on the data server"}

The lock state machine is orthogonal to the chunk lifecycle in
{{fig-chunk-state-machine}}: a chunk in any of EMPTY, PENDING,
FINALIZED, or COMMITTED MAY simultaneously be in any of the
four lock states.  The errored bit (set by CHUNK_ERROR, cleared
by CHUNK_REPAIRED) is a third orthogonal axis and is not drawn;
CHUNK_ERROR may set the bit in any state, and CHUNK_REPAIRED
clears it as part of completing a repair sequence.  A CHUNK_LOCK
that arrives while the chunk is already LOCKED by a different
owner returns NFS4ERR_CHUNK_LOCKED with the existing owner's
chunk_owner4 in clr_owner ({{sec-CHUNK_LOCK}}).

##  Read-Time Generation Status {#sec-system-model-read-time-status}

Independent of the chunk lifecycle state
({{fig-chunk-state-machine}}) and the lock state
({{sec-CHUNK_LOCK}}), a data server distinguishes three
read-time statuses for any generation the caller names or
observes at a chunk index.  These are the higher-level
categories the CHUNK_READ per-chunk
status codes and the CHUNK_HEADER_READ discovery response classify
into:

AVAILABLE:
:  the generation's payload is held by the data server and
   its integrity check succeeds at read time.  A
   CHUNK_READ returns the payload with NFS4_OK.  A
   CHUNK_HEADER_READ that observes an AVAILABLE
   predecessor is the input the caller uses to decide
   whether CHUNK_ROLLBACK's restore case
   ({{sec-CHUNK_ROLLBACK}} "Rollback of COMMITTED
   Chunks") can succeed under the caller's own retention
   scope ({{sec-system-model-retention-scope}}).

ERRORED:
:  the owner-to-index association is still recorded but
   the payload is not readable -- the persisted checksum
   or guard check fails at read time
   ({{sec-NFS4ERR_PAYLOAD_NOT_ATOMIC}}), the underlying
   storage is unreachable, or the chunk carries the
   errored bit set by an earlier CHUNK_ERROR.  A CHUNK_READ returns
   NFS4ERR_PAYLOAD_NOT_ATOMIC (or another per-chunk
   status appropriate to the failure); the client
   reports the fault via LAYOUTERROR and the metadata
   server arranges repair.  An ERRORED generation is
   observable -- its owner triple can be discovered -- but
   not consumable.

ABSENT:
:  the data server holds no generation at the requested
   chunk index (the chunk is EMPTY) or holds no
   generation matching the requested owner triple.  A
   CHUNK_READ returns the synthetic-hole response
   ({{sec-CHUNK_READ}}) or per-chunk NFS4ERR_NOENT.  A
   CHUNK_HEADER_READ that names a predecessor and finds
   ABSENT returns the absence in its per-chunk response
   fields; a CHUNK_ROLLBACK that names such a
   predecessor returns NFS4ERR_NO_PREDECESSOR
   ({{sec-NFS4ERR_NO_PREDECESSOR}}) or NFS4ERR_INVAL per
   the rules under "Deletion Atomicity and Invalidated
   Triples" ({{sec-CHUNK_ROLLBACK}}).

The three statuses are exhaustive at read time: any
generation the caller might reference is exactly one of
AVAILABLE, ERRORED, or ABSENT.  A generation can
transition from AVAILABLE to ERRORED (via CHUNK_ERROR
or a checksum failure) and from ERRORED back to
AVAILABLE (via a successful repair sequence).  The
transition from AVAILABLE or ERRORED to ABSENT is a
release under the retention scope rule
({{sec-system-model-retention-scope}}) coupled with the
payload/association biconditional
({{sec-system-model-payload-association-biconditional}}):
the payload and its owner-to-index association are
released together and the generation vanishes from the
observable set.  There is no transition from ABSENT
back to any observable status for the same owner
triple: the invalidated-triple rule ("Deletion
Atomicity and Invalidated Triples" under
{{sec-CHUNK_ROLLBACK}}) forbids resurrection.

##  Consistency Guarantees {#sec-system-model-consistency}

The protocol provides per-chunk linearizability on COMMITTED
state:

1.  Once CHUNK_COMMIT returns success to a writer for a given
    chunk, every subsequent CHUNK_READ whose stateid postdates
    the COMMIT observes either that writer's data or the data of
    a later committed write.  A reader MUST NOT observe a
    rolled-back write as if it had committed.

2.  Concurrent writers on the same chunk in multi-writer mode
    serialize via chunk_guard4.  On guard conflict one writer
    succeeds; the other receives NFS4ERR_CHUNK_GUARDED and MUST
    either abandon the write or re-read and retry.  At most one
    generation becomes COMMITTED per serialized decision.

3.  During repair, the chunk's lock is held continuously -- first
    by the original writer, then transferred to the metadata-server escrow
    owner after authorization withdrawal and drain, and finally adopted by the repair
    client via CHUNK_LOCK_FLAGS_ADOPT.  No writer that did not
    hold the lock may observe or mutate the chunk.  The
    invariant "a chunk with a live lock has exactly one logical
    owner at any instant" is preserved across revocation.

Across multiple chunks the protocol makes no multi-chunk
atomicity or ordering guarantee.  A reader that reads chunk A
at one offset and chunk B at another MAY observe A's new value
and B's old value simultaneously.  Applications that require
multi-chunk atomicity MUST layer it above this protocol -- for
example, via file-level checksums, application-level generation
fields, or external transaction managers.

The chunk is the unit of atomicity:

: Two properties follow.

1.  Chunk-aligned writes do not interfere.  Two concurrent
    writers whose writes cover disjoint chunks -- even writes
    that cover adjacent chunks -- never race.  Each write
    terminates independently at COMMITTED per the per-chunk
    linearizability rule above.

2.  Sub-chunk overlapping writes from different writers
    produce chunk-resolution-granularity contention.  When two
    concurrent writers target overlapping byte ranges within a
    single chunk, chunk_guard4 resolves them: one writer's
    entire chunk-generation wins and becomes COMMITTED; the
    other writer sees NFS4ERR_CHUNK_GUARDED and is expected to
    re-read and retry if it wishes to apply its change on top
    of the winning generation (see
    {{sec-NFS4ERR_CHUNK_GUARDED}}).  The protocol does NOT
    produce byte-level merges of overlapping sub-chunk writes:
    the losing writer's bytes are not preserved as a partial
    update within the winning generation.

Applications that require byte-level write merging or sub-chunk
ordering guarantees MUST serialize such writes externally, for
example via NFSv4 byte range locks ({{RFC8881}}, Section 12).
The chunk size that bounds the atomicity unit for a given file
is the product of ffv2m_striping_unit_size and the stripe width
W in {{Section 7 of I-D.haynes-nfsv4-flexfiles-v2}}; applications can query
fattr4_coding_block_size (see {{Section 18 of I-D.haynes-nfsv4-flexfiles-v2}})
to learn the effective chunk size and align their writes
accordingly.

This choice -- chunk-boundary atomicity rather than stripe- or
block-boundary atomicity -- is load-bearing for the rest of the
consistency story: the chunk_guard4 CAS evaluates at the chunk
level, the PENDING / FINALIZED / COMMITTED state machine is per
chunk, CHUNK_LOCK is per chunk, and repair via CB_CHUNK_REPAIR
operates on chunks.  A different atomicity boundary would
require redefining those primitives.

Erasure-coded reads:
:  A reader of an erasure-coded file reconstructs the plaintext
   from any sufficient subset of k shards of the (k + m)-shard
   stripe; the guard values on those shards MUST agree.  Shards
   with stale guards are ignored.  This is not a quorum read in
   the Paxos sense -- there is no voting on a value; there is
   only reconstruction of the single value identified by the
   current guard.

Rollback invariant:
:  The data server MUST retain the prior FINALIZED or COMMITTED
   content of a chunk while any successor PENDING or FINALIZED
   chunk exists.
   A corollary of this rule is the lowest-guard-recoverable
   property: as long as at least k data servers in the mirror
   set retain the chunk at some generation G or lower, the
   payload that was COMMITTED at generation G (or earlier) can
   be reconstructed.  This is the correctness basis for
   CHUNK_ROLLBACK (see {{sec-CHUNK_ROLLBACK}}): rollback does not
   synthesize data, it simply selects the lowest-generation
   chunks whose guards agree across the mirror set and discards
   the higher-generation PENDING or FINALIZED chunks that
   triggered the rollback.  The protocol never relies on locating
   or reconstructing data from outside the mirror set.

Visibility of non-committed state:
:  PENDING and FINALIZED chunks MUST NOT be globally visible.
   CHUNK_READ returns only COMMITTED content; a CHUNK_READ whose
   target chunk is currently PENDING or FINALIZED sees the
   predecessor COMMITTED content (or an EMPTY chunk if none
   exists), not the in-progress successor.  A writer observing
   its own PENDING or FINALIZED chunk MAY receive the in-progress
   content under the originating authorization. An independently
   authorized repair actor can inspect it after the explicit custody
   transfer in {{sec-system-model-retention-scope}}. No other
   authorization context gains that visibility merely by matching
   an anonymous stateid, principal, client tag, or common layout state.
   The retention window that makes the prior COMMITTED content
   available to CHUNK_READ and to CHUNK_ROLLBACK is itself
   bounded; see {{sec-system-model-retention-scope}} for the
   normative scoping rule.

##  Ownership and Scope of Retained Prior Content {#sec-system-model-retention-scope}

The rollback invariant requires retention of the predecessor while
an unsettled PENDING or FINALIZED successor can require demotion or
repair. Authorization retirement triggers settlement; it does not
make the needed predecessor disposable.

Owner:
:  The data server MUST record an originating authorization context
   alongside each private successor and its chunk_owner4. Trusted
   coupling records the immutable grant's stateid, issuer, target
   client, principal, and client tag. Backend-only coupling records
   its corresponding authorization context.

   For loose coupling, the context MUST distinguish the confirmed
   data-server clientid and its incarnation, the credential used to
   authorize the operation, and the file's synthetic-credential
   fencing generation. The credential component is the stable
   authorization identity: for AUTH_SYS, the effective uid and
   normalized group identities used for access. RPC stamps, encoding
   differences, connections, and transient authentication handles
   MUST NOT create a new origin when that identity is unchanged.
   The data server derives this context from
   the session and its local file-access state; no new wire field
   is needed. Anonymous stateid equality or a shared synthetic uid
   MUST NOT make different clients the same private owner.
   CHUNK_READ identifies the caller's context from its session and
   credentials. A new clientid, server incarnation, or fencing
   generation MUST NOT inherit private visibility or lifecycle
   authority through numeric equality with an old context. Unless
   the original context is provably recovered, access to its private
   state requires the existing explicit repair/custody transition.

Visibility and lifecycle authority:
:  Before COMMITTED, private successor data is visible only under
   the originating authorization or an authorized custody transfer.
   Other CHUNK_READ requests observe the predecessor COMMITTED or
   EMPTY state. A fresh token does not inherit private ownership
   because its principal or client tag matches the old token.
   The data server MUST reject attempts to finalize, commit, roll
   back, or unlock another context's private generation without the
   existing repair/custody authorization.

   After authorized escrow adoption, the repair actor's independent
   grant can inspect and settle the covered private generation under
   the held lock. The data server retains the originating generation's
   chunk_owner4 provenance until an explicit payload/lifecycle
   transition changes it. Custody transfer does not silently rewrite
   a stored owner triple or grant another user's ordinary authority.

Retention window:
:  The data server MUST preserve the successor, its required
   predecessor, and their ownership association until the successor
   commits, is safely demoted, or completes authorized repair.
   This obligation also covers a normal write that acquired no
   explicit CHUNK_LOCK. Expiry or revocation of a trusted token can
   occur while the pNFS client's metadata server lease remains valid.
   It does not
   end that retention. A replacement token cannot bypass settlement.

The orphan settlement rules in {{sec-system-model-progress}} retire
these records safely. Resource limits can restrict new admission;
they do not permit dropping content needed for an unsettled cohort.
The chunk state machine bounds retained generations; timer expiry
alone is not a safe garbage-collection event.

##  Owner-to-Index Persistence Coupling {#sec-system-model-owner-persistence}

The wire lifecycle operations (CHUNK_COMMIT, CHUNK_FINALIZE, CHUNK_ROLLBACK) name generations by full
owner triple
({{sec-chunk_owner4}}) and require the data server to
locate the chunk-index each triple was written at.  For
that lookup to succeed after a data server restart, the
data server MUST persist the owner-to-index association
with a durability floor that matches the payload's:
without the association the payload can never again be
addressed by a lifecycle operation.

For private successors, the originating authorization context in
{{sec-system-model-retention-scope}} MUST survive to the same
durability floor. This includes the trusted grant's issuer, token,
principal, and client tag, or the loose context's client incarnation,
credential, and file fencing generation, as applicable.
FILE_SYNC or DATA_SYNC cannot retain private bytes while losing the
metadata needed to enforce visibility and lifecycle authority.
Retained predecessors and escrow custody preserve their required
ownership metadata through the same recovery transitions.

Uniqueness invariant (normative):

: An accepted owner triple is
UNIQUE across the live generations the data server holds
for a given file: at any instant there is at most one
live generation on any chunk of the file that matches
that full triple.  Two writers with distinct co_client_id
values cannot collide.  A single writer that reuses a
co_cohort_id + co_id pair within the same co_client_id
across two distinct chunk indices MUST NOT do so while
the earlier generation remains live; the data server MAY
reject a CHUNK_WRITE that attempts to create such a
collision with NFS4ERR_INVAL in the corresponding
cwr_block_status slot.  The predecessor-retention rule
({{sec-system-model-consistency}}) is compatible: a
retained predecessor and its successor on the same
chunk index MUST carry distinct triples (typically
distinct co_cohort_id under a shared co_client_id) so that
CHUNK_ROLLBACK can name each unambiguously.

Durability floor (normative, per CHUNK_WRITE {{sec-CHUNK_WRITE}} "Stability and Activation"):

: The durability requirement varies by the CHUNK_WRITE
  stability level:

  FILE_SYNC4:

  : both the chunk payload AND its owner-to-index
    association MUST survive a data server restart.

  DATA_SYNC4:

  : both the chunk payload AND its owner-to-index
    association MUST survive a data server restart.
    (The association is retrieval metadata for the
    payload; it shares the payload's durability floor.
    An implementation MAY treat DATA_SYNC4 identically
    to FILE_SYNC4.)

  UNSTABLE4:

  : the association MAY be lost on restart, but ONLY if
    the payload is also lost.  A data server MUST NOT
    retain payload without its associated owner triple;
    a payload whose association was lost is
    unaddressable by every lifecycle operation and MUST
    be treated as destroyed.  cwr_writeverf changes on
    any restart that loses UNSTABLE4 state, allowing the
    client to detect the loss.

A data server that cannot honor the durability floor
for a given stability level MUST reject the CHUNK_WRITE
with NFS4ERR_IO rather than accepting the payload without
its association.

The retention scope rule ({{sec-system-model-retention-scope}})
governs WHEN a predecessor generation's payload +
association may be released; the payload/association
biconditional in the next subsection governs the
INVARIANT that whenever the payload survives, the
association survives with it, and vice versa.

##  Payload and Association Biconditional {#sec-system-model-payload-association-biconditional}

For every generation the data server holds -- PENDING,
FINALIZED, or COMMITTED, including any predecessor
retained under the rollback invariant
({{sec-system-model-retention-scope}}) -- the chunk
payload and its owner-to-index association
({{sec-system-model-owner-persistence}}) MUST share a
lifetime.  A conforming data server MUST NOT release
one while retaining the other:

MUST NOT retain payload without association:

: A chunk payload whose owner-to-index association has
  been released is unaddressable by every lifecycle
  operation (CHUNK_COMMIT,
  CHUNK_FINALIZE,
  CHUNK_ROLLBACK) because
  those operations name generations by full owner
  triple ({{sec-chunk_owner4}}).  A data server that
  cannot locate the recorded chunk index for a
  presented triple returns the appropriate per-entry
  error under the release-scope split at
  {{sec-NFS4ERR_NO_PREDECESSOR}}: NFS4ERR_INVAL when
  the data server holds a concrete invalidation
  context that identifies the triple (structurally
  invalid, or released by an explicit CHUNK_ROLLBACK
  delete case within the session slot's replay-cache
  window), NFS4ERR_NO_PREDECESSOR otherwise.
  Retaining the payload while making it unaddressable
  serves no purpose and is prohibited.  The payload MUST be released
  atomically with the association.

MUST NOT release association while retaining payload:

: A recorded owner-to-index association refers to a specific
  chunk payload; the data server MUST NOT retain the
  association after releasing that payload.  A subsequent
  CHUNK_READ or lifecycle operation whose recorded index still
  points to a released payload would return data whose
  provenance the client cannot verify against its own writer
  history; forbidding this releases the client from having to
  detect such stale associations.

The biconditional is symmetric: released together,
retained together.  This coupling is what makes
CHUNK_ROLLBACK's delete case ({{sec-CHUNK_ROLLBACK}})
atomic -- invalidating a generation drops BOTH the
association and the payload in one step -- and what
makes CHUNK_ROLLBACK's restore case rely on the
predecessor's association surviving with its payload
as a single unit.  Data servers implementing an
on-disk chunk store SHOULD treat the association and
payload as the crash-consistent atomic unit at the
storage layer.

The retention scope rule
({{sec-system-model-retention-scope}}) governs WHEN the
pair may be released after safe settlement, including retained
custody for a retired grant's unsettled successor. This
biconditional governs the invariant that whenever release happens,
the association and payload go together.

##  Progress and Termination {#sec-system-model-progress}

Under the failure model above, the protocol guarantees the
following progress properties:

Data-path progress:
:  If all mirrors are reachable and none are failed, a
   CHUNK_WRITE followed by CHUNK_FINALIZE followed by
   CHUNK_COMMIT completes in O(1) round trips independent of
   cluster size.  In particular, there is no consensus round,
   no leader election, and no quorum voting on the write
   itself.  The three operations MAY be amortized across
   compounds: a steady-state writer sending a series of
   CHUNK_WRITEs can piggyback the CHUNK_FINALIZE of the previous
   write on the compound that carries the next write (for
   example, `SEQUENCE + PUTFH + CHUNK_FINALIZE + CHUNK_WRITE`),
   reducing the data-path happy case to a single round trip per
   CHUNK_WRITE rather than three.  The CHUNK_COMMIT for the
   final write in a sequence MAY similarly ride on the CLOSE
   compound.  These compound-packing optimizations are
   permitted by the normal NFSv4.2 compound rules and require
   no protocol extensions.

Repair termination:
:  Every CB_CHUNK_REPAIR completes in bounded time.  The client
   selected as the repair actor either:

   1.  returns NFS4_OK for every range in ccra_ranges (repair
       succeeded), or

   2.  returns NFS4ERR_PAYLOAD_LOST for one or more ranges (the
       erasure coding lost too many shards to reconstruct; the
       data is permanently unrecoverable), or

   3.  fails to respond within the ccra_deadline, in which case
       the metadata server MUST re-select under the rules in
       {{sec-repair-selection}} or MUST declare the ranges lost.

   NFS4ERR_PAYLOAD_LOST is terminal for the affected ranges.
   The protocol makes no further attempt to recover them.

Trust recovery:
:  After restart, trusted grants follow the control specification's
   record recovery or issuer-withdrawal rules in
   {{Section 4.4.10 of I-D.haynes-nfsv4-flexfiles-v2}}. Restored grants retain their
   original identities and valid lifetimes. Recovery does not assume
   an implicit pending-revalidation state or extend an old deadline.

Orphaned successor settlement:
:  Retirement of the originating authorization makes its unsettled
   PENDING or FINALIZED generations candidates for settlement.
   Trusted retirement includes terminal expiry and revocation,
   independently of the pNFS client's metadata server lease or NFS reclaim.
   The metadata server MUST drive the following recovery:

   1.  Identify the affected generations from retained records or
       data server inspection. If inspection cannot isolate them
       from live writers, quiesce the affected common coverage
       before selecting a repair action.

   2.  Preserve required predecessors and establish escrow custody
       for the affected range before conflicting access. Demote to
       a valid predecessor or select an independently authorized
       repair actor using the existing repair and adoption protocol.
       The data server performs the authorized transition without
       waiting for the retired token to become valid again.

   3.  Keep escrow custody until authorized transfer or explicit safe
       release after settlement. An NFS grace period, client lease
       renewal, or a new data token does not release that custody
       or revive the retired trusted value.

   4.  Bound settlement attempts using the repair deadlines and
       actor-reselection rules. A timeout does not discard pinned
       predecessor content or release an unsettled lock. If recovery
       cannot continue safely, retain custody and stop conflicting
       I/O rather than reporting a completed transition.

   A request presenting the retired trusted token receives
   NFS4ERR_BAD_STATEID. A new grant permits new authorized access,
   but old private generations follow the custody rules in
   {{sec-system-model-retention-scope}}. Backend-only authorization
   uses its own retirement signal with the same settlement floor.

The protocol does NOT guarantee progress if the metadata server
is unavailable for longer than its lease period -- this is the
standard NFSv4 lease assumption and is inherited unchanged.

##  Relation to Classical Consensus {#sec-system-model-consensus}

Classical consensus protocols (Paxos, Raft, Viewstamped
Replication) solve the problem of reaching agreement among
mutually-distrusting replicas in the absence of a trusted
coordinator.  They typically cost two or three round trips per
decision, require a majority of replicas to be live and
reachable for progress, and impose the overhead of leader
election and log replication.

This protocol is not a consensus protocol and does not attempt
to be.  Its approach instead is:

Designated coordinator:
:  The metadata server is the
   coordinator for a file.  Clients accept the metadata server's authority
   for layout grants, stateid registration, repair actor
   selection, and revocation.  This assumption is the same one
   made by {{RFC8434}} and all pNFS layout types to date.

Per-chunk CAS, not per-chunk voting:
:  Concurrent writes
   on the same chunk serialize via chunk_guard4 as a CAS
   primitive (see {{sec-chunk_guard4}}).  No replica vote is
   required; the data server that owns the chunk evaluates the
   guard locally and rejects stale writes with
   NFS4ERR_CHUNK_GUARDED.

Pessimistic locks off the critical path:
:  CHUNK_LOCK is
   used only during repair, never on the normal write path.
   Lock escrow (see {{sec-chunk_guard_mds}}) preserves the
   "exactly one owner" invariant across stateid revocation
   without requiring a consensus round to elect the next owner.

Erasure-coded reads replace quorum reads:
:  A reader
   reconstructs from any k of k + m shards with matching guards.
   No voting is needed because there is no disagreement to
   resolve: the guard identifies the single generation that was
   committed.

The result is a data path with O(1) round-trip cost independent
of the number of replicas, and a repair path whose cost is
bounded by the number of affected chunks rather than by the
cluster size.

Metadata-server high availability is orthogonal.  Deployments
that require a highly-available metadata server MAY replicate
metadata-server state across multiple metadata server instances
using classical consensus (Raft, Paxos, or equivalent).  Such
replication is implementation-defined; from a pNFS client's
perspective a highly-available metadata server looks like a
single metadata server that occasionally resets its session and
triggers grace-period reclaim, and the client's behavior is
already specified by {{RFC8881}}.  This protocol neither
requires nor precludes such an implementation.

##  Non-Goals {#sec-system-model-nongoals}

For clarity, the protocol explicitly does not provide:

Byzantine fault tolerance:
:  A data server that
   deliberately misreports its state, or a client that
   bypasses its own authentication, is outside the trust model.
   Deployments requiring Byzantine tolerance MUST add it in a
   layer above or below this protocol.

Metadata server high availability:
:  Single-metadata-server-per-file is the protocol model.  Metadata server
   high availability, if deployed, is implemented below the wire
   protocol and transparent to clients.

Cross-file atomicity:
:  Writes to multiple files are not
   atomic at the protocol level.  File-system-level transactions
   are not defined.

Multi-chunk atomicity within a single file:
:  COMMITs on
   distinct chunks are independent.  A reader may observe a
   partial write across chunks; applications must layer their
   own consistency if they need otherwise.

Global linearizability across unrelated files:
:  Each
   file's COMMITTED state is linearizable in isolation; no
   total order is defined across files.

Authenticated malicious client protection:
:  An
   authenticated client may write garbage into its own chunks
   with a correctly computed checksum; see
   {{sec-security-checksum-scope}}.  A bit-flip-class checksum
   is a transport-integrity check, not an adversarial-integrity
   check; cryptographic-class checksums detect adversarial
   modification by anyone other than the authenticated writer.

# NFSv4.2 Operations Allowed to Data Files {#sec-ds-ops}

For NFSv4.2 data files, this section defines which operations a
client MAY send, which operations the metadata server MAY send,
and which operations a data server MUST reject. Chunked encodings
use the CHUNK operations defined in {{sec-new-ops}}. PASSTHROUGH
also supports older NFS versions; their client data operations are
specified in {{sec-passthrough-data-ops}} and use the protocol
version advertised under {{Section 5.1 of I-D.haynes-nfsv4-flexfiles-v2}}.

The restrictions below apply only to operations directed at a data
file on a data server.  Clients retain the full NFSv4.2 operation
set for files visible through the metadata server, including the
operations prohibited below (RENAME, LINK, CLONE, COPY, ACL-scoped
SETATTR, and so on).  The metadata server MAY internally use
operations on data files that clients MUST NOT send, as part of
its control-plane duties for the file (see
{{sec-system-model-roles}}).

##  Control Plane: Metadata Server to Data Server {#sec-ops-mds}

When the metadata server acts as a client to a data server, it is
managing the data file on behalf of the metadata file's namespace.
A data server MUST support the following operations on data files
when issued by the metadata server:

-  SEQUENCE, PUTFH, PUTROOTFH, GETFH ({{RFC8881}} Sections 18.46,
   18.19, 18.21, 18.8): session and filehandle plumbing.
-  LOOKUP ({{Section 18.15 of RFC8881}}): directory traversal
   the metadata server issues when locating data files it has
   allocated for its use.
-  GETATTR ({{Section 18.7 of RFC8881}}): the metadata server issues
   GETATTR against the data file after a write layout is returned,
   to pull the post-write size, mtime, and other attributes back
   and reconcile its cached view.  Any other attribute queries
   the metadata server needs for the same purpose use the same
   operation.
-  SETATTR ({{Section 18.30 of RFC8881}}): data file truncate for
   metadata-server-level SETATTR(size) fan-out, and mode-bit
   initialization when the metadata server binds a data file to a
   new metadata-level file.  On a storage device advertising
   FFV2_COUPLING_SYNTHETIC_UIDS, SETATTR also carries the
   synthetic uid and gid rotation that fences clients
   ({{Section 4.2 of I-D.haynes-nfsv4-flexfiles-v2}}).
-  CREATE ({{Section 18.4 of RFC8881}}): the metadata server's own
   allocation of data files on the data server.
-  REMOVE ({{Section 18.25 of RFC8881}}): cleanup on metadata server file
   unlink.
-  OPEN, CLOSE ({{RFC8881}} Sections 18.16, 18.2): used by the
   metadata server when it acts as a client to the data server
   for I/O routed through the metadata server or through a
   proxy server on the metadata server's behalf.
-  EXCHANGE_ID, CREATE_SESSION, DESTROY_SESSION,
   BIND_CONN_TO_SESSION, DESTROY_CLIENTID ({{RFC8881}} Sections
   18.35, 18.36, 18.37, 18.34, 18.50): control-session
   management. For imported trusted stateid and metadata-server
   escrow operations, the metadata server negotiates
   EXCHGID4_FLAG_USE_PNFS_CONTROL with the data-server role. The
   data server applies the purpose and authenticated issuer checks
   in {{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}; imported trusted
   stateid operations also require EXCHGID4_FLAG_USE_TRUST_STATEID.
-  TRUST_STATEID, REVOKE_STATEID, BULK_REVOKE_STATEID: required only
   for FFV2_COUPLING_TRUSTED_STATEID, using the imported protocol.
   A backend-only deployment does not require these operations.

The metadata server MAY also use other NFSv4.2 operations on data
files as implementation-defined control-plane actions (for
example, COPY or CLONE to migrate a data file between data
servers during a proxy server operation).  The list above is the
minimum set a flexible file v2 layout data server MUST support for the
metadata server's use, subject to the stated coupling conditions.

##  Data Path: Client to Data Server {#sec-ops-client}

A pNFS client with an active flexible file v2 layout MUST restrict
the operations it issues against data files to the operations
defined below.  A data server that has identified the file as a
chunked data file (see {{sec-data-file-identification}}) MUST
reject any other operation on that file with NFS4ERR_NOTSUPP.

### Data-File Identification on the Data Server {#sec-data-file-identification}

The "MUST reject" rules in this section apply on the data server
side only to files the data server has identified as chunked data
files.  A data server identifies a file by any of the following
means, in decreasing order of authority:

fattr4_chunked_data_file = TRUE:

: The metadata server has set this attribute
  ({{sec-fattr4_chunked_data_file}}) when it allocated the
  file as a chunked data file.  This is the authoritative
  per-file identification and is required for a data server that
  supports the attribute.

Live TRUST_STATEID entry for the file:

: Under trusted-stateid tight coupling
  ({{Section 4.4 of I-D.haynes-nfsv4-flexfiles-v2}}), a live trust entry for the
  file registered via TRUST_STATEID
  identifies the file as under flexible file v2 layout
  management.  This is a
  fallback for data servers that do not yet support
  fattr4_chunked_data_file, and it is per-client rather
  than per-file, but it is sufficient to trigger the "MUST
  reject" rules for that client's operations against the file.

Deployment namespace convention:

: Deployments SHOULD export chunked data files in a namespace
  scope not shared with client-accessible file access, as one
  means of preventing a misconfigured or malicious client from
  reaching data files through a normal NFS mount.  A data server
  MAY apply the "MUST reject" rules to every file in a
  namespace configured for flexible file v2 layout data-file
  service, without
  per-file classification.  Note that a separate NFS export
  does not close direct filesystem access on the data server
  host itself; that is outside the scope of this specification.

If none of the above identifies the file, the data server cannot
reliably classify it and the client-side "MUST NOT" rules in this
section remain the primary defense.  Client-side compliance is
mandatory in all deployment modes regardless of what the data
server can enforce.

### Session and Identity Plumbing

Required for all protection modes:

-  SEQUENCE, PUTFH, GETFH, PUTROOTFH ({{RFC8881}} Sections 18.46,
   18.19, 18.8, 18.21).
-  EXCHANGE_ID, CREATE_SESSION, DESTROY_SESSION,
   BIND_CONN_TO_SESSION, DESTROY_CLIENTID ({{RFC8881}} Sections
   18.35, 18.36, 18.37, 18.34, 18.50).
-  RECLAIM_COMPLETE ({{Section 18.51 of RFC8881}}).
-  SECINFO, SECINFO_NO_NAME ({{RFC8881}} Sections 18.29, 18.45):
   discovery of acceptable security flavors on the data
   server.

These operations are baseline NFSv4.2 session plumbing and are
supported on data files as on any NFSv4.2 file.

### Stateid Model on the Data Server {#sec-ds-stateid-model}

A client presents the ffv2fi_stateid paired with the selected data
filehandle. Under trusted coupling this is an independent trusted
data stateid, not the common layout stateid or a metadata-server
open, lock, or delegation stateid. A client does not OPEN the data
file to obtain this authorization. Backend-only entries follow their
backend protocol's data-stateid rules.

OPEN, share-mode coordination, byte-range locks, and delegations
remain metadata server responsibilities. Chunk-range locks use
CHUNK_LOCK and chunk_owner4, independently of layout sequencing.
The mandatory-lock restriction in {{Section 4.3 of I-D.haynes-nfsv4-flexfiles-v2}} remains
applicable; chunk locks do not replace NFSv4 mandatory byte-range
lock enforcement.

For trusted grants, {{Section 4.4.3 of I-D.haynes-nfsv4-flexfiles-v2}} defines identity,
mode, client tag, physical authorization, and common-layout scope.
Different identities can hold concurrent grants; possessing the
common layout stateid does not authorize a different identity.
The data server validates the operation under that grant before
applying its chunk CAS, cohort, and lock rules. Per-open stateid
sequencing does not order these independent chunk operations.

### GETATTR on a Data File

GETATTR MAY be issued by a client against a data file.  The
primary use case is repair: a repair actor selected by
CB_CHUNK_REPAIR may need to query the
per-server file size or allocation state when reconstructing a
payload, and the proxy server described informally in
{{sec-system-model-roles}} similarly benefits from attribute
queries on surviving mirrors.  Diagnostic use is also permitted.

Clients MUST NOT treat GETATTR values returned by a data server as
authoritative for any file attribute (size, timestamps, owner,
mode, ACL, and so on).  The metadata server is the sole authority
for file attributes.  Values returned by a data server reflect the
per-server data file instance only and MAY diverge from the
metadata server's view, particularly during a write layout's
lifetime or during a proxy server transition.  A client that uses a
data-server GETATTR result to determine the file's visible size
will observe inconsistencies.

### SETATTR on a Data File {#sec-setattr-on-data-file}

Clients MUST NOT issue SETATTR against a data file.  A data server
that has identified the file as a chunked data file (see
{{sec-data-file-identification}}) MUST reject a client SETATTR
with NFS4ERR_NOTSUPP.

Attribute changes on data files MUST be reconciled with the
metadata server's view and cannot be applied unilaterally by a
client.  A client that wants to truncate, change the mode, change
ownership, or otherwise modify attributes on a file MUST issue
SETATTR to the metadata server for the file's metadata server handle; the
metadata server fans the change out to the data files as a
control-plane operation.

This rule explicitly covers truncate (SETATTR with size in the
bitmap): a client MUST NOT truncate a data file directly.  See
{{sec-mds-truncate-ec}} for how the metadata server handles
truncate on chunked files.  Similarly, a client MUST NOT
issue DEALLOCATE against a data file; see the next subsection.

### Metadata-Server-Driven Truncate on Chunked Files {#sec-mds-truncate-ec}

A client that wants to truncate a chunked file MUST
issue SETATTR(FATTR4_SIZE) to the metadata-server filehandle
(see {{sec-setattr-on-data-file}}).  The metadata server
translates the logical truncate into per-shard size changes
across the data servers in each mirror.  For
FFV2_ENCODING_REPLICATED, per-shard size equals the logical
truncate size; for erasure-coded encodings the per-shard sizes
are derived from the geometry parameters below.

Stripe-aligned truncate:
:  When the new size lies on a stripe boundary (including
   zero), no chunk re-encoding is required.  The metadata
   server computes per-shard sizes from the encoding geometry it
   issued in the layout (k, m, and the projection parameters
   for Mojette; see {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-mojette}}) and issues
   per-data-server SETATTR(FATTR4_SIZE) with the computed
   per-shard size.  Geometry parameters are sufficient
   arithmetic; no encoding implementation is required at the
   metadata server.

Non-stripe-aligned truncate:
:  When the new size falls within a stripe, the data shards
   covering the partial stripe must be truncated and the
   parity shards re-encoded from the truncated data.  Because
   re-encoding requires running the erasure transform, the
   metadata server MUST delegate this case to an encoding-aware
   actor: either a proxy server for proxy-mediated truncate, or
   an encoding-aware client selected per {{sec-repair-selection}}
   via CB_CHUNK_REPAIR with the
   affected partial-stripe chunks as the repair target.  If
   neither path is available, the metadata server MUST return
   NFS4ERR_NOTSUPP to the originating SETATTR.

The metadata server knows encoding geometry from the layout but
is not required to include an encoding implementation.  The
delegation rule above accommodates a metadata server that has
geometry knowledge only.

### PASSTHROUGH Data Files (FFV2_ENCODING_PASSTHROUGH) {#sec-passthrough-data-ops}

For a mirror whose ffv2m_encoding_type_data is
FFV2_ENCODING_PASSTHROUGH (see {{Section 19.2 of I-D.haynes-nfsv4-flexfiles-v2}}),
data transfer and write stability use READ, WRITE, and COMMIT.
For NFSv3, these operations are defined in {{RFC1813}} and carry
no stateid. For NFSv4, their definitions are in {{RFC8881}}. The
coupling model and stateid rules are specified in
{{Section 4.3 of I-D.haynes-nfsv4-flexfiles-v2}}; the trusted stateid binding is specified in
{{Section 4.4 of I-D.haynes-nfsv4-flexfiles-v2}}.

The following operation requirements apply to NFSv4 data files.
Operations defined in NFSv4.2 are permitted only when the device
advertises NFSv4.2.

Required:

-  READ ({{Section 18.22 of RFC8881}}).
-  WRITE ({{Section 18.32 of RFC8881}}).
-  COMMIT ({{Section 18.3 of RFC8881}}).

Optional (the client MAY send, and the data server MAY support):

-  READ_PLUS ({{Section 15.10 of RFC7862}}): hole-aware reads.
-  SEEK ({{Section 15.11 of RFC7862}}): hole and data detection.
-  ALLOCATE ({{Section 15.1 of RFC7862}}): space reservation hint.

The client MUST NOT send:

-  DEALLOCATE ({{Section 15.4 of RFC7862}}): hole punching is a
   metadata-server responsibility; the client issues DEALLOCATE
   on the metadata-server filehandle, and the metadata server
   fans out to the data servers as a control-plane operation.

### Chunked Data Files

For a mirror whose ffv2m_encoding_type_data is any of the chunked
encoding types named by the layout -- i.e., every
FFV2_ENCODING_* value except FFV2_ENCODING_PASSTHROUGH (see
{{Section 19.2 of I-D.haynes-nfsv4-flexfiles-v2}}) -- client operations use the
CHUNK operations rather than READ / WRITE / COMMIT.  This
includes FFV2_ENCODING_REPLICATED, whose per-shard payload is
the input bytes verbatim but is dispatched via the CHUNK
operations to carry the per-chunk checksum and guard
({{tbl-ops-allowed}} legend).

Required for all chunked clients:

-  CHUNK_WRITE.
-  CHUNK_READ.
-  CHUNK_FINALIZE.
-  CHUNK_COMMIT.
-  CHUNK_HEADER_READ.
-  CHUNK_LOCK and CHUNK_UNLOCK.
-  CHUNK_ROLLBACK.

Required for clients that participate in repair:

-  CHUNK_ERROR.
-  CHUNK_REPAIRED.
-  CHUNK_WRITE_REPAIR.

Clients MUST NOT send:

-  READ, WRITE, COMMIT against a chunked data file.  A
   data server MUST reject these with NFS4ERR_NOTSUPP and MAY
   log the client for operator attention; this case is almost
   always a client bug in which the client did not inspect the
   mirror's ffv2m_encoding_type_data before issuing I/O.
-  READ_PLUS, SEEK, ALLOCATE, DEALLOCATE against a chunked
   data file.  Chunk-level allocation is a metadata-server
   responsibility.
-  SETATTR against a chunked data file (the general
   prohibition in {{sec-setattr-on-data-file}} applies to all
   data files; truncate in particular is handled by the
   metadata server per {{sec-mds-truncate-ec}}).

### Operations That MUST NOT Be Sent to a Data File

Clients MUST NOT send the following operations to a data server
on a data file, regardless of protection mode.  A data server
that has identified the file as a chunked data file (see
{{sec-data-file-identification}}) MUST return NFS4ERR_NOTSUPP:

-  OPEN, CLOSE, OPEN_DOWNGRADE, OPEN_CONFIRM ({{RFC8881}}
   Sections 18.16, 18.2, 18.18, 18.20).  Opens occur on the
   metadata server; the selected layout file-info pair supplies
   the data authorization stateid.
-  LOCK, LOCKU, LOCKT, RELEASE_LOCKOWNER ({{RFC8881}} Sections
   18.10, 18.11, 18.13, 18.24).  Byte-range locks on data files
   are not supported; chunked files use CHUNK_LOCK, and
   PASSTHROUGH files rely on metadata-server coordination.
-  DELEGPURGE, DELEGRETURN, WANT_DELEGATION ({{RFC8881}} Sections
   18.5, 18.6 and {{Section 15.3 of RFC7862}}).  Delegations are
   issued by the metadata server.
-  Any operation whose purpose is to manipulate the file's
   namespace: RENAME, LINK, SYMLINK, CREATE (at the client's
   file-creation use, not the metadata server's own
   allocation of data files on the data server described
   above), REMOVE.  Namespace
   operations belong on the metadata server.
-  Any ACL-scoped SETATTR or GETATTR bit (FATTR4_ACL,
   FATTR4_DACL, FATTR4_SACL).  Access control on data files is
   delegated to the metadata server.
-  CLONE, COPY, COPY_NOTIFY, OFFLOAD_CANCEL, OFFLOAD_STATUS
   ({{RFC7862}} Sections 15.13, 15.2, 15.3, 15.8, 15.9).
   File-level data migration is a metadata-server responsibility.
-  LAYOUTGET, LAYOUTCOMMIT, LAYOUTRETURN, LAYOUTSTATS,
   LAYOUTERROR, GETDEVICEINFO, GETDEVICELIST ({{RFC8881}}
   Sections 18.43, 18.42, 18.44, {{RFC7862}} Sections 15.7,
   15.6, {{RFC8881}} Sections 18.40, 18.41).  Layout operations
   belong on the metadata server.
-  TRUST_STATEID, REVOKE_STATEID, BULK_REVOKE_STATEID
   ({{sec-TRUST_STATEID}}, {{sec-REVOKE_STATEID}},
   {{sec-BULK_REVOKE_STATEID}}).  These are metadata-server-to-data-server
   control-plane operations; a data server rejects them with
   NFS4ERR_PERM when received on a client session (see
   {{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}).

-  NFSv4 READ, WRITE, and COMMIT ({{RFC8881}} Sections 18.22,
   18.32, 18.3).  Chunked data files use CHUNK_READ,
   CHUNK_WRITE, and CHUNK_COMMIT respectively; NFSv4
   byte-range READ / WRITE / COMMIT bypasses the chunk
   envelope (chunk_guard4 CAS, per-chunk checksum, lifecycle
   state) that this document's consistency guarantees depend
   on.  A data server that has identified the file as a
   chunked data file MUST reject NFSv4 READ / WRITE / COMMIT
   with NFS4ERR_NOTSUPP.  PASSTHROUGH data files
   ({{Section 19.2 of I-D.haynes-nfsv4-flexfiles-v2}}) are non-chunked and continue
   to use NFSv4 READ / WRITE / COMMIT normally; their
   fattr4_chunked_data_file is FALSE
   ({{sec-fattr4_chunked_data_file}}).

### CHUNK Operations on Non-Chunked Data Files

The reciprocal rule: clients MUST NOT send CHUNK operations
(CHUNK_READ, CHUNK_WRITE, CHUNK_FINALIZE, CHUNK_COMMIT,
CHUNK_ROLLBACK, CHUNK_HEADER_READ, CHUNK_LOCK, CHUNK_UNLOCK,
CHUNK_ERROR, CHUNK_REPAIRED, CHUNK_WRITE_REPAIR) to a data
server on a file that is not a chunked data file.  Non-chunked
data files (PASSTHROUGH mirrors, and any file the metadata
server has not marked as chunked) do not carry a chunk envelope
and cannot honor CHUNK operation semantics.  A data server that
has identified the file as non-chunked (fattr4_chunked_data_file
= FALSE) MUST reject CHUNK operations against that file with
NFS4ERR_NOTSUPP.  A data server that cannot identify the file
under any of the paths in {{sec-data-file-identification}}
relies on the client-side "MUST NOT" as the primary defense; a
client with an active layout will not present a chunked-layout
stateid against a non-chunked file, so standard stateid
validation ({{Section 8.2 of RFC8881}}) catches the misdirected
CHUNK operation with NFS4ERR_BAD_STATEID before the chunk-layer
rules apply.

##  Callback Path: Data Server to Client

A data server does not call back directly to pNFS clients.
Recall notifications and repair coordination flow through the
metadata server's backchannel session with the client.  The
callbacks a client will observe that affect its data files are:

-  CB_LAYOUTRECALL ({{Section 20.3 of RFC8881}}).
-  CB_NOTIFY_DEVICEID ({{Section 20.12 of RFC8881}}).
-  CB_RECALL_ANY ({{Section 20.6 of RFC8881}}).
-  CB_CHUNK_REPAIR.

A data server influences these callbacks only indirectly, via
LAYOUTERROR reports the client issues to the metadata server or
by returning error codes that prompt the client to report.  A
data server MUST NOT attempt to send CB_* operations to clients
directly.

##  Summary Table

The classification below adapts the operation taxonomy of
{{Section 17 of RFC8881}} (REQUIRED / RECOMMENDED / OPTIONAL /
MUST NOT IMPLEMENT) to the two-direction per-operation view a
Flexible File Version 2 data server requires.  Two of the four
labels in the table below match {{RFC8881}} usage; the other
two are extensions specific to this document.

REQUIRED:
:  The data server MUST support the operation on this path.
   Matches {{Section 17 of RFC8881}} REQ.

OPTIONAL:
:  The data server MAY support the operation; if it does, the
   actor in this column MUST tolerate the absence of support.
   Matches {{Section 17 of RFC8881}} OPT.

MUST NOT:
:  The actor in this column MUST NOT send the operation, and
   the data server MUST reject it with NFS4ERR_NOTSUPP.  This
   per-direction prohibition extends {{Section 17 of RFC8881}}'s
   single-axis MUST NOT IMPLEMENT classification: an operation
   may be forbidden on one path (client to data server) while
   required on another (metadata server to data server).
   SETATTR is the canonical example.

MAY:
:  The metadata server MAY use the operation as an
   implementation-defined control-plane action.  Not in
   {{Section 17 of RFC8881}}; specific to the metadata-server-to-data-server
   path in this document.

 | Operation                        | Client -> data server                | metadata server -> data server          |
 | ---
 | SEQUENCE, PUTFH, GETFH, PUTROOTFH | REQUIRED                   | REQUIRED           |
 | EXCHANGE_ID, CREATE_SESSION, DESTROY_SESSION, BIND_CONN_TO_SESSION, DESTROY_CLIENTID | REQUIRED | REQUIRED  |
 | RECLAIM_COMPLETE                  | REQUIRED                   | REQUIRED           |
 | SECINFO, SECINFO_NO_NAME          | REQUIRED                   | MAY                |
 | GETATTR                           | OPTIONAL (non-authoritative) | REQUIRED         |
 | SETATTR                           | MUST NOT                   | REQUIRED           |
 | LOOKUP, CREATE, REMOVE            | MUST NOT                   | REQUIRED           |
 | READ, WRITE, COMMIT               | REQUIRED (PASSTHROUGH); MUST NOT (chunked) | MAY |
 | READ_PLUS, SEEK, ALLOCATE         | OPTIONAL (PASSTHROUGH); MUST NOT (chunked) | MAY |
 | DEALLOCATE                        | MUST NOT                   | MAY                |
 | CHUNK_WRITE, CHUNK_READ, CHUNK_FINALIZE, CHUNK_COMMIT, CHUNK_HEADER_READ, CHUNK_LOCK, CHUNK_UNLOCK, CHUNK_ROLLBACK | REQUIRED (chunked); MUST NOT (PASSTHROUGH) | not used |
 | CHUNK_ERROR, CHUNK_REPAIRED, CHUNK_WRITE_REPAIR | REQUIRED (chunked repair actors); MUST NOT (PASSTHROUGH) | not used |
 | OPEN, CLOSE, OPEN_DOWNGRADE, OPEN_CONFIRM | MUST NOT           | OPTIONAL (proxy I/O) |
 | LOCK, LOCKU, LOCKT, RELEASE_LOCKOWNER | MUST NOT               | MUST NOT           |
 | DELEGPURGE, DELEGRETURN, WANT_DELEGATION | MUST NOT            | MUST NOT           |
 | RENAME, LINK, SYMLINK             | MUST NOT                   | MUST NOT           |
 | CLONE, COPY, COPY_NOTIFY, OFFLOAD_CANCEL, OFFLOAD_STATUS | MUST NOT | MAY (data migration) |
 | LAYOUTGET, LAYOUTCOMMIT, LAYOUTRETURN, LAYOUTSTATS, LAYOUTERROR, GETDEVICEINFO, GETDEVICELIST | MUST NOT | MUST NOT |
 | ACL-scoped GETATTR/SETATTR bits   | MUST NOT                   | MAY                |
 | TRUST_STATEID, REVOKE_STATEID, BULK_REVOKE_STATEID | MUST NOT  | REQUIRED (trusted coupling) |
 | CHUNK_ESCROW_INSTALL, CHUNK_ESCROW_RELEASE, CHUNK_ESCROW_ENUMERATE, CHUNK_ESCROW_TAKEOVER | MUST NOT | REQUIRED |
{: #tbl-ops-allowed title="NFSv4.2 operations allowed on data files"}

The (PASSTHROUGH) and (chunked) qualifiers in the client-to-data-server
column select by the mirror's ffv2m_encoding_type_data value.
FFV2_ENCODING_PASSTHROUGH ({{Section 19.2 of I-D.haynes-nfsv4-flexfiles-v2}}) uses
NFSv3 WRITE / READ or NFSv4 READ / WRITE directly and does not
use the CHUNK operations.  Every other standards-track encoding
(any FFV2_ENCODING_* value other than FFV2_ENCODING_PASSTHROUGH;
see {{Section 6 of I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}) is (chunked): it uses CHUNK_WRITE and CHUNK_READ and
MUST NOT use the RFC 8881 READ / WRITE / COMMIT operations
against the data server.  FFV2_ENCODING_REPLICATED replicates
the payload verbatim across N shards but dispatches via the
CHUNK operations so each shard carries the per-chunk checksum
this version of the layout type relies on for end-to-end
integrity ({{Section 19.3 of I-D.haynes-nfsv4-flexfiles-v2}}).


#  New NFSv4.2 Error Values

NFS4ERR_TRUST_REQUIRED is imported from
{{I-D.haynes-nfsv4-trusted-stateids}}. Its CHUNK applicability and
recovery are defined in {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}. The values
defined locally follow below.

~~~ xdr
   ///
   /// /* Erasure Coding error constants; added to nfsstat4 enum */
   ///
   /// const NFS4ERR_ENCODING_NOT_SUPPORTED         = 10097;
   /// const NFS4ERR_PAYLOAD_NOT_ATOMIC           = 10098;
   /// const NFS4ERR_CHUNK_LOCKED                 = 10099;
   /// const NFS4ERR_CHUNK_GUARDED                = 10100;
   /// const NFS4ERR_PAYLOAD_LOST                 = 10101;
   /// const NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED = 10102;
   /// const NFS4ERR_NO_PREDECESSOR               = 10103;
   /// const NFS4ERR_NO_ADOPTABLE_LOCK            = 10104;
   /// const NFS4ERR_STALE_ESCROW                 = 10105;
   /// const NFS4ERR_STALE_MDS_EPOCH              = 10106;
   /// const NFS4ERR_PARTIAL                      = 10107;
   ///
~~~
{: #fig-errors-xdr title="Errors XDR" }

The new error codes are shown in {{fig-errors-xdr}}.

## Error Definitions

 | Error                          | Number | Description   |
 |---
 | NFS4ERR_ENCODING_NOT_SUPPORTED   | 10097  | {{sec-NFS4ERR_ENCODING_NOT_SUPPORTED}} |
 | NFS4ERR_PAYLOAD_NOT_ATOMIC | 10098  | {{sec-NFS4ERR_PAYLOAD_NOT_ATOMIC}} |
 | NFS4ERR_CHUNK_LOCKED | 10099  | {{sec-NFS4ERR_CHUNK_LOCKED}} |
 | NFS4ERR_CHUNK_GUARDED | 10100  | {{sec-NFS4ERR_CHUNK_GUARDED}} |
 | NFS4ERR_PAYLOAD_LOST | 10101  | {{sec-NFS4ERR_PAYLOAD_LOST}} |
 | NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED | 10102 | {{sec-NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED}} |
 | NFS4ERR_NO_PREDECESSOR | 10103 | {{sec-NFS4ERR_NO_PREDECESSOR}} |
 | NFS4ERR_NO_ADOPTABLE_LOCK | 10104 | {{sec-NFS4ERR_NO_ADOPTABLE_LOCK}} |
 | NFS4ERR_STALE_ESCROW | 10105 | {{sec-NFS4ERR_STALE_ESCROW}} |
 | NFS4ERR_STALE_MDS_EPOCH | 10106 | {{sec-NFS4ERR_STALE_MDS_EPOCH}} |
 | NFS4ERR_PARTIAL | 10107 | {{sec-NFS4ERR_PARTIAL}} |
{: #tbl-protocol-errors title="Error Definitions"}

### NFS4ERR_ENCODING_NOT_SUPPORTED (Error Code 10097) {#sec-NFS4ERR_ENCODING_NOT_SUPPORTED}

The client requested a ffv2_encoding_type4 which the metadata server
does not support.  I.e., if the client sends a layout_hint requesting
an erasure encoding type that the metadata server does not support,
this error code can be returned.  The client might have to send the
layout_hint several times to determine the overlapping set of
supported erasure encoding types.

### NFS4ERR_PAYLOAD_NOT_ATOMIC (Error Code 10098) {#sec-NFS4ERR_PAYLOAD_NOT_ATOMIC}

The client encountered a payload in which the blocks were non-atomic
and stay non-atomic.  As the client can not tell if another
client is actively writing, it informs the metadata server of this
error via LAYOUTERROR.  The metadata server can then arrange for
repair of the file.

### NFS4ERR_CHUNK_LOCKED (Error Code 10099) {#sec-NFS4ERR_CHUNK_LOCKED}

The client tried an operation on a chunk which resulted in the data
server reporting that the chunk was locked. The client will then
inform the metadata server of this error via LAYOUTERROR.  The
metadata server can then arrange for repair of the file.

### NFS4ERR_CHUNK_GUARDED (Error Code 10100) {#sec-NFS4ERR_CHUNK_GUARDED}

The client tried a guarded CHUNK_WRITE on a chunk which did not match
the guard on the chunk in the data file. As such, the CHUNK_WRITE was
rejected and the client should refresh the chunk it has cached.

### NFS4ERR_PAYLOAD_LOST (Error Code 10101) {#sec-NFS4ERR_PAYLOAD_LOST}

Returned by a repair actor on the CB_CHUNK_REPAIR response
(ccrr_status) to indicate that the identified ranges cannot be
repaired and the underlying data is no longer recoverable.
Causes include: too few surviving shards to meet the
reconstruction threshold (Katz criterion for Mojette, any
k-of-(k + m) subset for Reed-Solomon Vandermonde), inability to
roll back to a previously committed payload because that payload
is also lost, or exhaustion of all FFV2_DS_FLAGS_REPAIR data
servers available in the layout with no additional replacement
reachable from the metadata server's out-of-band pool.

On receipt of NFS4ERR_PAYLOAD_LOST from a repair actor, the
metadata server MUST NOT retry the repair by selecting a
different client -- the payload is damaged.  Subsequent client
access to the affected ranges MUST fail: a CHUNK_READ (or an
NFSv4 READ against a damaged PASSTHROUGH range) returns
NFS4ERR_PAYLOAD_LOST; a CHUNK_WRITE that overwrites a damaged
range in its entirety MAY succeed and produce a new atomic
generation for that range (the write does not depend on the
damaged prior content), but a partial-range write that would
require reading the damaged bytes returns NFS4ERR_PAYLOAD_LOST
as well.  Client NFSv4 implementations MUST surface
NFS4ERR_PAYLOAD_LOST to the calling application as the POSIX
errno EIO; a client MAY additionally record a more specific
diagnostic (e.g., Linux EMEDIUMTYPE) in an out-of-band log or
attribute, but the application-visible errno is EIO for
portability.  The metadata server MAY additionally reflect the
damage in an attribute-level indicator or operator-facing
notification, but those mechanisms are outside the scope of
this specification.

NFS4ERR_PAYLOAD_LOST is distinct from NFS4ERR_DELAY (transient;
metadata server MAY extend the deadline or re-select) and from
NFS4ERR_IO (per-operation failure; metadata server MAY retry or
re-select).  Only NFS4ERR_PAYLOAD_LOST is terminal.

### NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED (Error Code 10102) {#sec-NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED}

Returned by the client on LAYOUTRETURN to indicate that the
layout's ffv2m_checksum_algorithm
({{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}) names a checksum_algorithm4
({{sec-checksum4}}) that the client does not implement.
The client returns the layout with this error code rather
than attempting CHUNK operations it cannot validate.

On receipt, the metadata server MAY:

-  issue a new layout for the same file naming a different
   checksum_algorithm4 that the client supports (if the
   file's policy permits any of the algorithms the client
   does support); or

-  deny the layout request, in which case the client MUST
   either fall back to metadata-server-mediated I/O or report an I/O
   error to the application.

NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED is distinct from
NFS4ERR_BADLAYOUT (generic "this layout shape is unusable"):
the explicit per-checksum-algorithm signal lets the metadata
server discriminate "client can't read this layout because
of the checksum algorithm" from "client can't read this
layout for some other reason" and respond accordingly.

### NFS4ERR_NO_PREDECESSOR (Error Code 10103) {#sec-NFS4ERR_NO_PREDECESSOR}

Returned on a CHUNK_ROLLBACK
against a COMMITTED chunk when the caller names a
predecessor generation whose owner-to-index association
is no longer recorded by the data server, and no other
per-entry error covers the situation.  This is the "no
restorable predecessor" outcome of the restore case
described under "Rollback of COMMITTED Chunks": the
predecessor's payload+association pair was released some
time earlier under the retention scope rule
({{sec-system-model-retention-scope}}) -- by lease expiry,
by an earlier CHUNK_ROLLBACK delete case, or by any
other terminal transition -- and the data server cannot
restore what it no longer holds.

NFS4ERR_NO_PREDECESSOR is a per-entry status (a caller
that names several generations in a single
CHUNK_ROLLBACK MAY receive NFS4ERR_NO_PREDECESSOR on
some slots and NFS4_OK or other per-entry errors on
others).  It is a data-plane result, NOT a
control-plane failure: the caller reached the data
server successfully, was authorized, and the operation
evaluated normally -- the named predecessor simply
does not exist to restore.

NFS4ERR_NO_PREDECESSOR is distinct from NFS4ERR_INVAL
(the triple was invalidated by an explicit delete case
and cannot be resurrected -- see "Deletion Atomicity and
Invalidated Triples") and from NFS4ERR_PAYLOAD_LOST
(terminal payload loss reported on CB_CHUNK_REPAIR).
The data server distinguishes NFS4ERR_NO_PREDECESSOR
from NFS4ERR_INVAL on the basis of what the data server
can concretely observe about the presented triple, NOT
on historical knowledge the data server may no longer
retain:

NFS4ERR_INVAL:

: returned in exactly the cases where the data server can
  concretely recognize the presented triple as invalid:

  Structurally invalid:

  : the triple is malformed or truncated, or names a
    different file or a different data server.

  Within-window release:

  : a prior explicit CHUNK_ROLLBACK delete case released the
    association and the current request falls within the
    same session slot's replay-cache window of that
    CHUNK_ROLLBACK, so the data server still holds the
    concrete invalidation context that identifies this
    triple as released-by-delete-case.

NFS4ERR_NO_PREDECESSOR:

: covers every other case in which the data server holds no
  association for the presented triple, including:

  Retention-scope release:

  : release under the retention scope rule (lease expiry,
    storage-pressure release).

  Post-window release:

  : the eventual release of a triple invalidated by an
    earlier delete case whose replay-cache window has since
    elapsed.

  No surviving record:

  : a well-formed triple for this file and this data server
    for which the data server holds no surviving record and
    no concrete invalidation context.

An implementation that does not retain a per-triple record
after release cannot distinguish "the data server never
recorded this triple" from "the data server recorded and later
released this triple" outside a live invalidation context, and
this specification does not require it to: both cases resolve
to NFS4ERR_NO_PREDECESSOR under the "no surviving record" case
above.  The two errors are
not interchangeable: NFS4ERR_INVAL is a caller-side
signal that the client MUST NOT retry the same
identity, while NFS4ERR_NO_PREDECESSOR is a data-plane
signal that the caller MAY fall back to
best-effort reconstruction via CHUNK_WRITE_REPAIR.

A client that receives NFS4ERR_NO_PREDECESSOR MAY fall
back to reconstructing authoritative bytes from
surviving shards and writing them via
CHUNK_WRITE_REPAIR under a
new owner triple; that fallback is best-effort and
MAY itself terminate at NFS4ERR_PAYLOAD_LOST if no
authoritative source exists.  A client that requires
the restored generation to retain the predecessor's
original owner triple in cases where the retention
scope ({{sec-system-model-retention-scope}}) would
otherwise permit release MUST use the metadata-server escrow
control plane ({{sec-CHUNK_ESCROW_INSTALL}}
through {{sec-CHUNK_ESCROW_TAKEOVER}}), which pins
the predecessor's payload and its owner-to-index
association jointly against that release rule for as
long as the escrow-lock or a client-owned lock
adopted from it remains in continuous custody (see
{{sec-composed-rollback}}).

### NFS4ERR_NO_ADOPTABLE_LOCK (Error Code 10104) {#sec-NFS4ERR_NO_ADOPTABLE_LOCK}

Returned by CHUNK_LOCK when a
repair actor attempts to adopt a metadata-server escrow lock
({{sec-chunk_guard_mds}}) and no such adoption is
possible on the data server for the requested range.
There are four state-level causes:

- no metadata-server escrow lock is installed on the data server
  for the requested range;
- a metadata-server escrow lock is installed but its
  escrow_id4 ({{sec-escrow_id4}}) does not match
  the identity the repair actor presents;
- the range's escrow lock is currently under a
  reconciliation hold following a metadata-server
  incarnation change (see
  {{sec-CHUNK_ESCROW_TAKEOVER}}) and cannot be
  adopted until the hold clears; or
- the escrow was already adopted by a different
  repair actor whose adoption remains active.

Authorization-level failures -- the caller is not
the metadata-server-designated repair actor for
this escrow, or the caller lacks credentials for
the escrow's scope -- surface as NFS4ERR_ACCESS
rather than NFS4ERR_NO_ADOPTABLE_LOCK, so that no
data-plane information about the current adopter is
leaked to an unauthorized caller.

On receipt of NFS4ERR_NO_ADOPTABLE_LOCK, the repair
client MUST report the outcome to the metadata
server via CB_CHUNK_REPAIR's per-range status array
({{sec-CB_CHUNK_REPAIR}}) and MUST NOT
unilaterally acquire a fresh CHUNK_LOCK, retry the
adoption, or invoke the discovery/fallback path of
NFS4ERR_NO_PREDECESSOR
({{sec-NFS4ERR_NO_PREDECESSOR}}) -- the four causes
above are all control-plane conditions the metadata
server is best placed to resolve (by reissuing the
escrow, waiting for the reconciliation hold to
clear, or abandoning the repair).

### NFS4ERR_STALE_ESCROW (Error Code 10105) {#sec-NFS4ERR_STALE_ESCROW}

Returned by CHUNK_ESCROW_RELEASE when the escrow_id4
the metadata server presents does not match any
escrow currently installed on the data server for
the referenced range.  Two causes lead to the same
wire outcome:

- no escrow covers the referenced range at the
  data server (whether never installed, released
  earlier, or consumed by a repair adoption); or
- an escrow covers the range but its recorded
  escrow_id4 differs from the one presented (the
  presented identity is a stale reference to an
  earlier installation).

The data server MUST NOT alter any current lock or
escrow state as a side effect of returning
NFS4ERR_STALE_ESCROW: the response reports "the
identity you presented is not what I hold" without
changing what is held.  In particular, if the range
carries a metadata-server escrow lock whose escrow_id4 differs
from the presented identity, that lock survives the
call unchanged; and if the range carries a
client-owned lock that was previously adopted from
an escrow whose identity matches, that adopted
lock is not affected by a release of the presented
(now-stale) identity.

### NFS4ERR_STALE_MDS_EPOCH (Error Code 10106) {#sec-NFS4ERR_STALE_MDS_EPOCH}

Returned by CHUNK_ESCROW_INSTALL, CHUNK_ESCROW_RELEASE, or
CHUNK_ESCROW_ENUMERATE when the supplied epoch is no longer current
or its lease has expired, and by CHUNK_ESCROW_TAKEOVER when its epoch
compare fails. For the loose chunk-file SETATTR fence in
{{Section 4.2 of I-D.haynes-nfsv4-flexfiles-v2}}, it also reports an unbound, stale, or expired
control-clientid incarnation binding. The rejected request MUST NOT
change owner/group, locks, custody, or private data.

A superseded incarnation MUST NOT retry the rejected operation using
its old epoch. It requires a valid fresh incarnation-lease proof and
successful CHUNK_ESCROW_TAKEOVER before resuming. A legitimate current
incarnation whose control clientid is unbound or whose lease expired
MAY establish or refresh that binding through the existing same-epoch
renewal form, subject to its proof and authorization checks. The
rejected operation MUST NOT be retried until the required takeover or
renewal succeeds. TAKEOVER itself remains exempt from the ongoing
lease-expiry check because it is the recovery path; its authenticated
proof and compare-and-advance checks still apply.

This error is distinct from NFS4ERR_ACCESS for failed authorization
and NFS4ERR_STALE_ESCROW for a mismatched escrow identity. It reports
invalid incarnation authority for the request, rather than a missing
individual escrow. A successful renewal can restore an otherwise
current control client's fence binding without changing the epoch.

### NFS4ERR_PARTIAL (Error Code 10107) {#sec-NFS4ERR_PARTIAL}

Returned as the top-level status of a
CB_CHUNK_REPAIR response ({{sec-CB_CHUNK_REPAIR}})
when the repair actor evaluated every named range
but at least one range's per-range status is not
NFS4_OK.  The per-range status array
(ccrr_range_status) is authoritative for the
outcome of each range; NFS4ERR_PARTIAL is the
top-level signal that the metadata server MUST
consume the per-range array rather than treating
the response as uniformly successful or uniformly
failed.

NFS4ERR_PARTIAL is distinct from operation-wide
errors (decode failures, authorization failures,
session state failures) that fail every range at
once: those return the operation-wide error at the
top level with an EMPTY per-range array.
NFS4ERR_PARTIAL requires a co-indexed array with
one entry per named range and MAY carry any mix
of NFS4_OK and per-range failure codes.

## Operations and Their Valid Errors

The operations and their valid errors are presented in
{{tbl-ops-and-errors}}.  All error codes not defined in this document
are defined in {{Section 15 of RFC8881}} and {{Section 11 of RFC7862}}.

 | Operation          | Errors |
 | ---
 | CHUNK_COMMIT       | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_DELAY, NFS4ERR_FHEXPIRED, NFS4ERR_INVAL, NFS4ERR_IO, NFS4ERR_NOTSUPP, NFS4ERR_REP_TOO_BIG, NFS4ERR_SERVERFAULT, NFS4ERR_STALE, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_ERROR        | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_SERVERFAULT, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_FINALIZE     | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_DELAY, NFS4ERR_FHEXPIRED, NFS4ERR_INVAL, NFS4ERR_IO, NFS4ERR_NOTSUPP, NFS4ERR_REP_TOO_BIG, NFS4ERR_SERVERFAULT, NFS4ERR_STALE, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_HEADER_READ  | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_DELAY, NFS4ERR_FHEXPIRED, NFS4ERR_INVAL, NFS4ERR_IO, NFS4ERR_NOTSUPP, NFS4ERR_PAYLOAD_LOST, NFS4ERR_REP_TOO_BIG, NFS4ERR_SERVERFAULT, NFS4ERR_STALE, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_LOCK         | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_CHUNK_LOCKED, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_NO_ADOPTABLE_LOCK, NFS4ERR_SERVERFAULT, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_READ         | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_DELAY, NFS4ERR_FHEXPIRED, NFS4ERR_IO, NFS4ERR_NOTSUPP, NFS4ERR_PAYLOAD_LOST, NFS4ERR_PAYLOAD_NOT_ATOMIC, NFS4ERR_REP_TOO_BIG, NFS4ERR_SERVERFAULT, NFS4ERR_STALE, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_REPAIRED     | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_SERVERFAULT, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_ROLLBACK     | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_NO_PREDECESSOR, NFS4ERR_REP_TOO_BIG, NFS4ERR_SERVERFAULT, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_UNLOCK       | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_SERVERFAULT, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_WRITE        | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_CHUNK_GUARDED, NFS4ERR_CHUNK_LOCKED, NFS4ERR_DELAY, NFS4ERR_FHEXPIRED, NFS4ERR_INVAL, NFS4ERR_IO, NFS4ERR_NOSPC, NFS4ERR_NOTSUPP, NFS4ERR_REP_TOO_BIG, NFS4ERR_SERVERFAULT, NFS4ERR_STALE, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_WRITE_REPAIR | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_DELAY, NFS4ERR_FHEXPIRED, NFS4ERR_INVAL, NFS4ERR_IO, NFS4ERR_NOSPC, NFS4ERR_NOTSUPP, NFS4ERR_REP_TOO_BIG, NFS4ERR_SERVERFAULT, NFS4ERR_STALE, NFS4ERR_TRUST_REQUIRED |
 | CHUNK_ESCROW_INSTALL   | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_CHUNK_LOCKED, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_PERM, NFS4ERR_SERVERFAULT, NFS4ERR_STALE_MDS_EPOCH |
 | CHUNK_ESCROW_RELEASE   | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_PERM, NFS4ERR_SERVERFAULT, NFS4ERR_STALE_ESCROW, NFS4ERR_STALE_MDS_EPOCH |
 | CHUNK_ESCROW_ENUMERATE | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_PERM, NFS4ERR_SERVERFAULT, NFS4ERR_STALE_MDS_EPOCH |
 | CHUNK_ESCROW_TAKEOVER  | NFS4_OK, NFS4ERR_ACCESS, NFS4ERR_BADXDR, NFS4ERR_INVAL, NFS4ERR_NOTSUPP, NFS4ERR_PERM, NFS4ERR_SERVERFAULT, NFS4ERR_STALE_MDS_EPOCH |
{: #tbl-ops-and-errors title="Operations and Their Valid Errors"}

## Callback Operations and Their Valid Errors

The callback operations and their valid errors are presented in
{{tbl-cb-ops-and-errors}}.  All error codes not defined in this document
are defined in {{Section 15 of RFC8881}} and {{Section 11 of RFC7862}}.

 | Callback Operation| Errors                                       |
 | ---
 | CB_CHUNK_REPAIR | NFS4_OK, NFS4ERR_BADXDR, NFS4ERR_BAD_STATEID, NFS4ERR_DEADSESSION, NFS4ERR_DELAY, NFS4ERR_ENCODING_NOT_SUPPORTED, NFS4ERR_INVAL, NFS4ERR_IO, NFS4ERR_ISDIR, NFS4ERR_LOCKED, NFS4ERR_NOTSUPP, NFS4ERR_OLD_STATEID, NFS4ERR_PARTIAL, NFS4ERR_PAYLOAD_LOST, NFS4ERR_SERVERFAULT, NFS4ERR_STALE |
{: #tbl-cb-ops-and-errors title="Callback Operations and Their Valid Errors"}

## Errors and the Operations That Use Them

The errors and the operations that use them are presented in
{{tbl-errors-and-ops}}.  All operations not defined in this document
are defined in {{Section 18 of RFC8881}} and {{Section 15 of RFC7862}}.

 | Error                            | Operations                  |
 | ---
 | NFS4ERR_REP_TOO_BIG | CHUNK_COMMIT, CHUNK_FINALIZE, CHUNK_HEADER_READ, CHUNK_READ, CHUNK_ROLLBACK, CHUNK_WRITE, CHUNK_WRITE_REPAIR |
 | NFS4ERR_ENCODING_NOT_SUPPORTED     | CB_CHUNK_REPAIR, LAYOUTGET  |
 | NFS4ERR_PAYLOAD_NOT_ATOMIC       | CHUNK_READ                  |
 | NFS4ERR_CHUNK_LOCKED             | CHUNK_LOCK, CHUNK_WRITE, CHUNK_ESCROW_INSTALL |
 | NFS4ERR_CHUNK_GUARDED            | CHUNK_WRITE                 |
 | NFS4ERR_PAYLOAD_LOST             | CHUNK_HEADER_READ, CHUNK_READ, CB_CHUNK_REPAIR |
 | NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED | LAYOUTGET              |
 | NFS4ERR_NO_PREDECESSOR           | CHUNK_ROLLBACK              |
 | NFS4ERR_NO_ADOPTABLE_LOCK        | CHUNK_LOCK                  |
 | NFS4ERR_STALE_ESCROW             | CHUNK_ESCROW_RELEASE        |
 | NFS4ERR_STALE_MDS_EPOCH          | CHUNK_ESCROW_INSTALL, CHUNK_ESCROW_RELEASE, CHUNK_ESCROW_ENUMERATE, CHUNK_ESCROW_TAKEOVER, SETATTR (loose chunk-file fence) |
 | NFS4ERR_PARTIAL                  | CB_CHUNK_REPAIR             |
 | NFS4ERR_TRUST_REQUIRED | CHUNK_COMMIT, CHUNK_ERROR, CHUNK_FINALIZE, CHUNK_HEADER_READ, CHUNK_LOCK, CHUNK_READ, CHUNK_REPAIRED, CHUNK_ROLLBACK, CHUNK_UNLOCK, CHUNK_WRITE, CHUNK_WRITE_REPAIR |
{: #tbl-errors-and-ops title="Errors and the Operations That Use Them"}

# Attribute 90: fattr4_chunked_data_file {#sec-fattr4_chunked_data_file}

~~~ xdr
   /// typedef bool                      fattr4_chunked_data_file;
   ///
   /// const FATTR4_CHUNKED_DATA_FILE  = 90;
   ///
~~~
{: #fig-fattr4_chunked_data_file title="XDR for fattr4_chunked_data_file" }

The new attribute fattr4_chunked_data_file (see
{{fig-fattr4_chunked_data_file}}) is an OPTIONAL to NFSv4.2
attribute a data server uses to classify a data file as a
chunked-encoding data file for the purpose of enforcing the client
restrictions in {{sec-ops-client}}.  When set to TRUE, the file is
under flexible file v2 layout chunked-encoding management by a
metadata server; the
data server MUST apply the "MUST reject" rules on client operations
against such files (see {{sec-data-file-identification}}).  When
FALSE or absent, no such enforcement is triggered by this attribute
alone.

Only the metadata server sets this attribute; the metadata server
sets it as part of allocating a chunked-encoding data file on the
data server.  Clients MUST NOT SETATTR this attribute; a data
server MUST reject a client SETATTR of FATTR4_CHUNKED_DATA_FILE
with NFS4ERR_INVAL.  A data server that does not support this
attribute falls back to the other identification methods described
in {{sec-data-file-identification}}.

The attribute describes the format of the file's content rather
than a property that can be applied to content already written:
when TRUE, the file holds chunks; when FALSE, it holds the data as
the writer supplied it.  Changing the attribute on a file that is
not empty would reinterpret existing content under a format it was
not written in, in either direction, and the resulting
misinterpretation is not detectable from the attribute alone.

The value is therefore fixed once the file holds data.  The
metadata server MUST NOT change the attribute on a file that is
not empty, and a data server MUST reject a SETATTR of
FATTR4_CHUNKED_DATA_FILE against a file that is not empty with
NFS4ERR_INVAL, whether the request arrives from a client or over
the metadata server's control session.  A metadata server that
allocates a data file before it has selected the encoding for that
file MAY set the attribute to its final value at any point while
the file remains empty.  How a data server determines that a file
is not empty is an implementation matter.

# New NFSv4.2 Common Data Structures

## chunk_cohort_id4 {#sec-chunk_cohort_id4}

~~~ xdr
   /// typedef uint64_t   chunk_cohort_id4;
~~~
{: #fig-chunk_cohort_id4 title="XDR for chunk_cohort_id4" }

The chunk_cohort_id4 is a 64-bit writer-chosen opaque identifier
that names a single write transaction (a "cohort" of chunks written
together in one CHUNK_WRITE batch, or across several CHUNK_WRITEs
that a single writer chooses to associate as one logical
transaction).  Under the shared-cohort model
({{sec-CHUNK_WRITE}}), every chunk in a batch carries the same
chunk_cohort_id4 so that lifecycle operations (CHUNK_FINALIZE,
CHUNK_COMMIT, CHUNK_ROLLBACK) can name the transaction as a
whole.  The data server treats chunk_cohort_id4 opaquely: it does
NOT interpret the value beyond equality comparison, and it is NOT
required to be monotonic, dense, or ordered in any way.  Writers
MUST choose a new chunk_cohort_id4 per distinct write transaction
so that transactions can be distinguished on the data server; the
uniqueness scope required is per-(writer, file), not global.  A
writer with sufficient state MAY generate chunk_cohort_id4 values
from a counter, a random 64-bit source, a hashed transaction
identifier, or any other locally convenient scheme, subject to
the per-writer uniqueness rule.

On the wire, a single CHUNK_WRITE carries a 12-byte cohort
header (chunk_cohort_id4 + writer's cg_client_id) once for
the batch, followed by, per chunk in the batch, the tagged
checksum4 and the opaque chunk payload, as shown in
{{fig-chunk-wire-layout}}.  The payload length is carried
separately in the CHUNK_WRITE4args cwa_chunks<> slot; the
diagram shows the header once and the per-chunk framing
that repeats.

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                    cwa_cohort_id (hi 32)                      |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                    cwa_cohort_id (lo 32)                      |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                       cwa_client_id                           |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                       cs_algorithm                            |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                        cs_value_len                           |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                    cs_value ... (variable)                    |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                    opaque payload ...                         |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

   Bytes 0-7:    cwa_cohort_id   (chunk_cohort_id4; 64-bit opaque
                                  writer-chosen cohort identifier;
                                  once per CHUNK_WRITE)
   Bytes 8-11:   cwa_client_id   (writer's layout-granted 32-bit
                                  client id; once per CHUNK_WRITE)
   Bytes 12-15:  cs_algorithm    (checksum_algorithm4; per chunk)
   Bytes 16-19:  cs_value_len    (XDR opaque length prefix; per chunk)
   Bytes 20-N:   cs_value        (checksum bytes; length per
                                  cs_algorithm's registered output;
                                  per chunk)
   Bytes N+1-M:  opaque payload  (encoded shard; variable length;
                                  per chunk)

   The checksum block (cs_algorithm + cs_value_len + cs_value)
   is the XDR encoding of one checksum4.
   For CHECKSUM_ALG_NONE the cs_value_len is zero and the
   payload follows immediately after byte 19.  The per-chunk
   framing (bytes 12 onward) repeats for each chunk in the
   batch; the cohort header (bytes 0-11) appears once per
   CHUNK_WRITE.  The per-chunk co_id values live in
   CHUNK_WRITE4args cwa_co_ids<> and are not part of this
   framing.
~~~
{: #fig-chunk-wire-layout title="CHUNK_WRITE wire framing: cohort header + per-chunk chunks"}

## chunk_guard4 {#sec-chunk_guard4}

~~~ xdr
   /// const CHUNK_GUARD_CLIENT_ID_NONE = 0x00000000;
   /// const CHUNK_GUARD_CLIENT_ID_MDS  = 0xFFFFFFFF;
   ///
   /// struct chunk_guard4 {
   ///     uint32_t   cg_gen_id;
   ///     uint32_t   cg_client_id;
   /// };
~~~
{: #fig-chunk_guard4 title="XDR for chunk_guard4" }

The chunk_guard4 (see {{fig-chunk_guard4}}) is the per-chunk
compare-and-swap (CAS) state used by CHUNK_WRITE to detect concurrent updates.  It is state
that the data server MAINTAINS per chunk; the writer transaction
identity (the "cohort") is carried separately by
chunk_cohort_id4 ({{sec-chunk_cohort_id4}}) and is NOT part of
chunk_guard4.  chunk_guard4 has two fields:

cg_gen_id:
:  A per-chunk monotonic generation counter, tracked by the data
   server.  Each chunk's gen_id starts at 0 when the chunk is
   first written and is incremented on each successful CHUNK_WRITE
   by any client.  cg_gen_id is NOT a timestamp -- the protocol
   does not rely on a global clock, and no interpretation of
   cg_gen_id as a wall-clock value is supported.  cg_gen_id
   values are NOT comparable across distinct chunks; a given
   cg_gen_id is only meaningful within the scope of a single
   chunk on a single file.  cg_gen_id is NOT a transaction
   identifier and MUST NOT be interpreted as naming or ordering
   write transactions: transaction identity is chunk_cohort_id4
   ({{sec-chunk_cohort_id4}}).

cg_client_id:
:  A 32-bit value established by the metadata server at the time
   the client's layout is granted (see {{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}} and
   ffv2m_client_id).  The metadata server MUST assign distinct
   cg_client_id values to distinct clients that hold concurrent
   write layouts on the same file.  cg_client_id is opaque with
   respect to client identity -- a data server MUST NOT
   interpret its bits as naming or ordering clients in any
   external sense.  The value supports two operations only:
   equality comparison (to detect whether the current writer is
   the client that last wrote a chunk) and numeric comparison
   (to implement the tiebreaker rule below).  The same
   cg_client_id value appears in the cohort record
   ({{sec-chunk_owner4}}) as co_client_id; the two are
   redundant carriers of the same layout-granted writer identity
   so that both CAS state and cohort records remain
   self-contained.

Uniqueness contract:
:  The chunk_guard4 pair (cg_gen_id, cg_client_id) identifies the
   MOST RECENT successful writer of a chunk plus that chunk's
   generation counter; it does NOT identify a specific write
   transaction (that role is filled by chunk_cohort_id4).
   Neither field alone is globally unique; two clients MAY
   observe the same cg_gen_id on distinct chunks (each chunk's
   counter is independent), and the cg_client_id is what makes
   concurrent writers distinguishable at the CAS layer.

Observability:
:  The data server exposes the chunk's current chunk_guard4 on
   the read path so that a client preparing a CAS update in
   multiple writer mode ({{sec-multi-writer}}) can obtain the
   expected prior value without racing.  Two operations return
   it: CHUNK_READ carries cr_guard in each read_chunk4
   ({{sec-CHUNK_READ}}), and CHUNK_HEADER_READ returns a
   chrr_guards<> array co-indexed with the other per-chunk
   arrays ({{sec-CHUNK_HEADER_READ}}).  A client places the
   observed pair into cwa_guard.cwg_guard and sets
   cwa_guard.cwg_check = TRUE on the subsequent CHUNK_WRITE; the data server compares against its
   currently-held chunk_guard4 and returns NFS4ERR_CHUNK_GUARDED
   on mismatch.

Deterministic contention resolution for concurrent writers:
:  When two or more clients race on the same chunk in the
   multi-writer mode, the losing writer -- the one whose CAS
   fails at any affected data server -- MUST roll back the
   chunks it already wrote for the affected transaction and
   retry under a fresh cohort id.  Convergence is achieved
   by making losing writers back off, not by having the data
   server pick a winner from the losing writer's state.
   This is the wire-level mechanism that implements the
   consistency invariant in {{sec-system-model-consistency}}
   ("one writer's entire chunk-generation wins and becomes
   COMMITTED; the other writer sees NFS4ERR_CHUNK_GUARDED and
   is expected to re-read and retry"); {{sec-system-model-progress}}
   documents the progress guarantee this rule underwrites.

   At CHUNK_WRITE (per data server, arrival-order):

   : the data server accepts the first CHUNK_WRITE whose
     chunk_guard4 CAS check succeeds against the chunk's
     current chunk_guard4 value.  Later writers whose CAS
     fails receive NFS4ERR_CHUNK_GUARDED for that chunk.
     Because arrival order can differ between data servers,
     different subsets of the mirror set MAY initially accept
     different clients' writes for different chunks; that is
     transient divergence, resolved by the client-driven
     rollback below.

   At NFS4ERR_CHUNK_GUARDED (client-driven rollback and retry):

   : a client that observes NFS4ERR_CHUNK_GUARDED on any
     chunk of an in-flight transaction MUST treat the entire
     transaction as lost.  It MUST issue CHUNK_ROLLBACK against every data server that
     accepted a CHUNK_WRITE under this transaction's cohort
     pair, so that the data server can release the PENDING
     state and revert cg_gen_id to the value it held before
     the losing writer's CAS succeeded.  The client then
     re-reads the chunks with CHUNK_READ, applies its intended
     change to the as-observed data, chooses a fresh
     cwa_cohort_id, and re-issues CHUNK_WRITE with
     cwa_guard.cwg_check = TRUE supplying the refreshed prior
     chunk_guard4.

   At CHUNK_FINALIZE (single winner already established):

   : by the time the mirror set converges, only one writer's
     cohort remains as the PENDING state for each affected
     chunk (all others have rolled back).  CHUNK_FINALIZE
     against that PENDING state succeeds; there is no
     tiebreaker comparison against the caller's co_client_id
     at FINALIZE.  A caller that attempts CHUNK_FINALIZE
     against a chunk whose current PENDING state carries a
     cohort pair not matching the caller's transaction MUST
     receive NFS4ERR_CHUNK_GUARDED and MUST proceed with the
     rollback-and-retry flow above.  A caller whose own
     PENDING state was overwritten by a different writer
     SHOULD also receive NFS4ERR_CHUNK_GUARDED (the caller no
     longer has a PENDING chunk to finalize).

   A client that has rolled back and retried but continues
   to observe NFS4ERR_CHUNK_GUARDED without forward
   progress after a bounded number of retries MUST
   escalate via LAYOUTERROR and the repair coordination
   flow in {{sec-repair-selection}}.  Bounded retry is a
   client-implementation matter; the protocol does not
   mandate a specific count, only that unbounded retry is
   forbidden so that a contentious workload cannot livelock
   without surfacing the contention to the metadata server.

   Client cg_client_id ordering is NOT used to pick a
   winner: the numeric ordering of cg_client_id values is
   arbitrary with respect to clients' external identities
   and MUST NOT be interpreted as a preference ordering
   over the clients themselves.  The arrival-order
   arbitration at each data server, combined with mandatory
   client rollback on CAS failure, is what makes the mirror
   set converge; the metadata server MAY still arrange
   cg_client_id assignment to influence diagnosis but MUST
   NOT rely on numeric ordering for correctness.

### Metadata-Server Assignment Rules for cg_client_id

To uphold the uniqueness contract, the metadata server MUST
follow these rules when assigning cg_client_id (that is, when
populating ffv2m_client_id at layout-grant time):

-  Two clients holding concurrent write layouts on the same
   file MUST receive distinct cg_client_id values. Trusted coupling
   additionally follows the issuer-wide client-tag rules in
   {{Section 4.4.3 of I-D.haynes-nfsv4-flexfiles-v2}}, including READ grants.

-  The reserved sentinel CHUNK_GUARD_CLIENT_ID_NONE (0x00000000)
   MUST NOT be assigned to any client; {{sec-chunk_guard_none}}
   gives the reason 0 is reserved.

-  The reserved sentinel CHUNK_GUARD_CLIENT_ID_MDS (0xFFFFFFFF)
   MUST NOT be assigned to any client.

-  A trusted client tag follows the retirement and settlement
   conditions in {{Section 4.4.3 of I-D.haynes-nfsv4-flexfiles-v2}} before reassignment.
   Backend-only assignments follow their backend's withdrawal rules.
   Under loose coupling, the prior layout MUST be returned or fenced
   and drained. In every model, all private generations and custody
   associated with the identifier MUST be settled before reuse.  The metadata server SHOULD
   avoid reusing a cg_client_id within a single lease period
   to simplify diagnosis of stale writes.

-  After metadata server restart, trusted tags follow grant recovery
   and withdrawal in {{Section 4.4.10 of I-D.haynes-nfsv4-flexfiles-v2}}. Backend-only
   assignments follow their backend recovery rules. Loose assignments
   MUST be recovered without aliasing active or unsettled owners, or
   old access MUST be fenced and drained and its private state settled
   before identifiers are reassigned. Reclaim cannot make an old client
   tag identify two concurrently authorized clients.

### Data-Server Collision Handling

A (cg_gen_id, cg_client_id) pair that the uniqueness contract
would otherwise render unique can nonetheless collide if a
client and the metadata server disagree about which
cg_client_id the client currently holds, or if a client
presents a spoofed cg_client_id.  The data server enforces the
contract locally:

-  If the data server receives a CHUNK_WRITE whose
   chunk_guard4 has the same (cg_gen_id, cg_client_id) as a
   chunk already in PENDING, FINALIZED, or COMMITTED state
   AND the presented payload differs from the retained
   payload, the data server MUST reject the write with
   NFS4ERR_CHUNK_GUARDED and SHOULD report the collision to
   the metadata server via LAYOUTERROR.  This situation is a
   protocol violation on one side of the conversation; the
   metadata server resolves it by revoking the offending
   client's layout and selecting a repair actor under
   {{sec-repair-selection}}.

-  If a client presents CHUNK_GUARD_CLIENT_ID_MDS as
   cg_client_id in any client-originated operation, the data
   server MUST reject the operation with NFS4ERR_INVAL (see
   {{sec-chunk_guard_mds}}).

-  Under trusted coupling, a cg_client_id that does not match the tsa_client_id
   recorded for the trusted data stateid under which the
   CAS operation is issued MUST be rejected with
   NFS4ERR_BAD_STATEID.  This (stateid, client_id) binding is
   registered by the metadata server via TRUST_STATEID; an unmatched cg_client_id is
   treated as a stale-layout condition, see
   {{Section 4.4 of I-D.haynes-nfsv4-flexfiles-v2}}.

### Reserved cg_client_id Value: CHUNK_GUARD_CLIENT_ID_NONE {#sec-chunk_guard_none}

The value `CHUNK_GUARD_CLIENT_ID_NONE` (0x00000000) is reserved.
It does not denote any client.  Reserving 0 prevents an
uninitialized cg_client_id field from passing as a real client
and ensures the deterministic tiebreaker (numerically lowest
wins, see {{sec-chunk_guard4}}) does not encode an implicit
priority via assignment of 0.

Clients MUST NOT present CHUNK_GUARD_CLIENT_ID_NONE as the
cg_client_id of any client-originated chunk_guard4 or
chunk_owner4.  A data server that receives such a value from
a client MUST reject the operation with NFS4ERR_INVAL.

### CHUNK_GUARD_CLIENT_ID_MDS and the Metadata-Server Escrow Lock {#sec-chunk_guard_mds}

The value `CHUNK_GUARD_CLIENT_ID_MDS` (0xFFFFFFFF) is reserved.
It denotes that the chunk lock is held by the metadata server
itself, in escrow during a repair coordination sequence (see
{{sec-repair-selection}}).  The data server produces a
chunk_guard4 with this cg_client_id when the metadata server
revokes the prior holder's stateid while that holder still holds
chunk locks; the locks MUST NOT be dropped and are transferred to
the metadata-server escrow owner instead.

The metadata server does not originate CHUNK_LOCK or CHUNK_WRITE
traffic on its own session.  Clients MUST NOT present
CHUNK_GUARD_CLIENT_ID_MDS as the cg_client_id of any
client-originated chunk_guard4 or chunk_owner4.  A data server
that receives such a value from a client MUST reject the
operation with NFS4ERR_INVAL.

The metadata-server escrow owner is released only by a CHUNK_LOCK from the
client selected via CB_CHUNK_REPAIR, carrying
CHUNK_LOCK_FLAGS_ADOPT.  See {{sec-CHUNK_LOCK}}.

Each named metadata-server escrow lock carries an escrow_id4
({{sec-escrow_id4}}) the metadata server chose at
CHUNK_ESCROW_INSTALL ({{sec-CHUNK_ESCROW_INSTALL}}) time
and presents on every subsequent operation that refers
to that lock (CHUNK_ESCROW_RELEASE, CB_CHUNK_REPAIR,
CHUNK_LOCK adoption via cla_adopt).  When a repair
client adopts the metadata-server escrow lock (CHUNK_LOCK with
CHUNK_LOCK_FLAGS_ADOPT), the data server MUST retain
the adopted escrow_id4 as durable custody metadata on
the resulting client-owned lock, for as long as a
subsequent revocation-transfer can occur that would
convert the client-owned lock back to a metadata-server escrow
lock (for example, when the client's lease later
expires while the lock is still held).  If such a
revocation-transfer occurs, the resulting new
metadata-server escrow lock MUST be installed with the SAME
escrow_id4 that was preserved as custody metadata,
not a fresh identity: this preserves the full durable
key `(file, escrow_id, data-server set)` across the entire
custody chain so that a metadata server's tuple
records can re-associate with the reappeared escrow
across an incarnation change (see
{{sec-CHUNK_ESCROW_ENUMERATE}} discovery).

An ordinary client lock that has never adopted a named escrow has
no prior escrow identity. Trusted retirement and loose-credential
fencing transfer it into durable unassigned issuer custody without
unlocking. The metadata server enumerates and names that custody
before adoption; see {{sec-CHUNK_ESCROW_ENUMERATE}} and
{{sec-CHUNK_ESCROW_INSTALL}}.

## chunk_owner4 {#sec-chunk_owner4}

~~~ xdr
   /// struct chunk_owner4 {
   ///     chunk_cohort_id4  co_cohort_id;
   ///     uint32_t          co_client_id;
   ///     uint32_t          co_id;
   /// };
~~~
{: #fig-chunk_owner4 title="XDR for chunk_owner4" }

The chunk_owner4 (see {{fig-chunk_owner4}}) is the "cohort
record" for a chunk: it identifies the write transaction that
produced the chunk and which of that transaction's chunks the
record refers to.  It is separate from chunk_guard4
({{sec-chunk_guard4}}), which is the per-chunk CAS state.  The
three fields together form the full owner triple.

co_cohort_id is the chunk_cohort_id4 shared by every chunk
written together in a single logical transaction (see
{{sec-CHUNK_WRITE}} and the discussion of chunk_cohort_id4
above).  Two chunks are members of the same write transaction
iff their (co_cohort_id, co_client_id) pairs are equal.
Lifecycle operations (CHUNK_FINALIZE, CHUNK_COMMIT,
CHUNK_ROLLBACK) name transactions by co_cohort_id + co_client_id.

co_client_id is the writer's layout-granted 32-bit identity, the
same value that appears as cg_client_id in the chunk_guard4 CAS
state (see {{sec-chunk_guard4}}).  It supports equality
comparison for matching cohort records to lifecycle operations.
The CAS and rollback rules in {{sec-chunk_guard4}} determine
multi-writer convergence.

co_id is a writer-supplied opaque per-chunk identifier the client
chooses at CHUNK_WRITE time (see {{sec-CHUNK_WRITE}}).  It is
NOT required to equal the chunk's file index; the client MAY
choose any uint32_t value, subject only to the uniqueness
constraint that within a single (co_cohort_id, co_client_id) all
co_id values MUST be distinct so that a subsequent lifecycle
operation can name individual chunks unambiguously.  The data
server treats co_id opaquely; it does NOT interpret the value
beyond equality comparison against the co_id values it previously
accepted from the client for this cohort.  Writers that would
otherwise choose file-index values MAY do so, but the wire
semantics do not privilege that choice.

Each distinct chunk-write transaction from a given client MUST
carry a unique co_cohort_id, so lifecycle operations can be
correlated with the transactions that produced them across all
data files.  The uniqueness scope required is per-(co_client_id,
file); different clients MAY independently pick colliding
co_cohort_id values because co_client_id disambiguates them.

## escrow_id4 {#sec-escrow_id4}

For the design rationale of the escrow control plane -- what
problem it solves and how the components compose -- see
{{sec-system-model-escrow}}.  This section defines the
identifier only.

~~~ xdr
   /// typedef opaque   escrow_id4[16];
~~~
{: #fig-escrow_id4 title="XDR for escrow_id4" }

The escrow_id4 is a 128-bit opaque identifier the
metadata server chooses for each metadata-server escrow lock
({{sec-chunk_guard_mds}}) it installs on a data
server.  It is distinct from the chunk_owner4 owner
triple ({{sec-chunk_owner4}}) that identifies a chunk
generation: the escrow identity refers to the
custody of a repair-scope lock, while the owner
triple refers to a specific generation's bytes.  The
two namespaces do not overlap and are compared only
within their own contexts (an escrow_id4 is never
matched against a chunk_owner4 field).

The escrow identity is threaded through the
metadata-server operations that manage escrow
custody: it appears in each escrow-family operation
this specification defines (CHUNK_ESCROW_INSTALL /
CHUNK_ESCROW_RELEASE / CHUNK_ESCROW_ENUMERATE /
CHUNK_ESCROW_TAKEOVER), in the callback that carries
the repair instruction (CB_CHUNK_REPAIR), and in the
CHUNK_LOCK argument variant that adopts an escrow
lock (see {{sec-CHUNK_LOCK}}).  A conforming
metadata server MUST choose nonzero escrow_id4 values that
are unique across every escrow it has ever installed
on any data server that might still recognize a
prior installation -- sufficient uniqueness is
provided by a 128-bit identifier drawn from a
metadata-server-incarnation prefix and a
per-incarnation monotonic counter, or by any
mechanism whose collision probability is negligible
across the lifetime of the deployment.  The metadata
server MUST NOT reuse an escrow_id4 whose lifecycle
is not provably complete.

The all-zero value is reserved. In CHUNK_ESCROW_ENUMERATE results
it denotes unassigned custody, not an escrow identity. It cannot
name an installation, release, callback assignment, or adoption.
Nonzero escrow identities have no protocol-defined internal structure.

The data server treats nonzero escrow_id4 values opaquely: it
compares two escrow_id4 values for equality when
matching a CHUNK_LOCK adoption against an
installed escrow, or when reconciling an escrow
tuple against a discovery response, and does not
interpret the internal structure.

## chunk_state_flags4 {#sec-chunk_state_flags4}

~~~ xdr
   /// const CHUNK_STATE_FLAGS_LOCKED  = 0x00000001;
   ///
   /// typedef uint32_t   chunk_state_flags4;
~~~
{: #fig-chunk_state_flags4 title="XDR for chunk_state_flags4" }

The chunk_state_flags4 is a 32-bit bitmask carried in per-chunk
result arrays (chrr_locked in CHUNK_HEADER_READ4resok, cr_locked
in read_chunk4) to report the read-time state of a chunk on the
data server.  The value 0 means "no state flags set"; each
defined bit indicates a specific state property.  Unassigned
bits are reserved for future revisions of this specification;
receivers MUST ignore bits they do not recognize so that
additions are additive on the wire.

CHUNK_STATE_FLAGS_LOCKED:

: the chunk currently has a CHUNK_LOCK held by some
  chunk_owner4.  This state is reported orthogonally to the
  per-chunk chrr_status / cr_status so that a locked chunk
  still surfaces its lifecycle state and chunk_owner4 to the
  inspector.

## Incarnation-Lease Proof {#sec-proof-profile}

CHUNK_ESCROW_TAKEOVER accepts a bounded
opaque proof payload identified by a proof profile
identifier.  The proof is not the metadata server's
own machine credential (which would only prove the
role, not the current exclusive incarnation): it is
an assertion issued by a single writer authority
external to the metadata server (a high-availability
manager, a cluster-consensus service, or an
operator-mediated recovery workflow) that only one
metadata-server instance currently holds the
incarnation lease.  The data server verifies the
proof before it will compare-and-advance its
recorded metadata-server epoch to the value the
takeover names.

~~~ xdr
   /// /* Registered proof profile identifier.  Values
   ///  * are allocated from the flexible file v2 layout
   ///  * proof-profile registry (see IANA Considerations,
   ///  * "Proof-Profile Registry").
   ///  */
   /// typedef uint32_t   proof_profile_id4;
   ///
   /// /* Reserved sentinel; MUST NOT appear on the wire. */
   /// const PROOF_PROFILE_UNSPECIFIED           = 0;
   ///
   /// /* Mandatory-to-implement profile:
   ///  * HA-authority-signed COSE_Sign1 lease token
   ///  * (see "Mandatory-to-Implement Profile" below).
   ///  */
   /// const PROOF_PROFILE_HA_AUTHORITY_ED25519  = 1;
   ///
   /// /* Upper bound (in bytes) on the proof payload
   ///  * a metadata server MAY present.
   ///  */
   /// const CETA_INCARNATION_PROOF_MAX4         = 4096;
~~~
{: #fig-proof-profile-typedef title="XDR for proof_profile_id4" }

### Mandatory-to-Implement Profile

A conforming implementation MUST support at least
one proof profile so that two independent
implementations can verify each other's takeover
proofs at the wire level without prior out-of-band
negotiation.  This specification designates the
following profile as mandatory-to-implement.

The mandatory profile carries a signed token whose
signer is the incarnation-lease authority (NOT the
metadata server itself).  The envelope is a
COSE_Sign1 structure (Section 4.2 of {{RFC9052}})
over a deterministic CBOR payload (Section 4.2 of
{{RFC8949}}) with the following normative choices:

Signature algorithm (mandatory-to-implement):

: Ed25519 (algorithm identifier -8 per {{RFC9053}}).  A
  conforming signer MUST use
  Ed25519; a conforming verifier MUST accept
  Ed25519.  Other signature algorithms (e.g.,
  ECDSA-P256 with identifier -7, RSASSA-PSS-SHA256
  with identifier -37) MAY be registered as
  additional profiles per the IANA Considerations.

kid header parameter:

: OPTIONAL.  A deployment
  with a single trust anchor MAY omit it; a
  deployment supporting key rotation or multiple
  trust anchors SHOULD include it so a data server
  can select the correct verification key.  Absent
  kid, the data server attempts verification
  against each configured trust anchor and accepts
  on the first match.

Payload map fields:

: the signed CBOR payload is a map with integer-keyed fields
  (per {{RFC9053}} convention for compact wire size).
  The mandatory-profile keys are:
   - 1 = principal (CBOR text string): the
     metadata-server principal that holds this
     incarnation.  Comparison is byte-for-byte
     against the RPCSEC_GSS authenticated name of
     the presenter (Section 5 of {{RFC7861}}),
     with no Unicode normalization or case
     folding; a deployment MUST provision the
     authority to sign tokens whose principal
     field is exactly the RPC-authenticated name
     the data server will observe.
   - 2 = epoch (CBOR uint): the metadata-server
     epoch value being claimed.  On presentation in
     CHUNK_ESCROW_TAKEOVER the data server
     MUST verify that this field equals
     ceta_new_epoch in the operation arguments; any
     mismatch is a signature-and-payload check
     failure at step 4 of "Presentation and
     Verification" below and returns NFS4ERR_ACCESS.
   - 3 = scope (CBOR text string): identifier of
     the data server or data-server set the token
     is valid for.  Comparison is byte-for-byte
     against the data-server-side value the
     deployment provisions at trust-anchor setup
     (see "Trust Anchor Provisioning" below); a
     data server accepts a token whose scope
     field exactly matches any scope identifier
     it has been provisioned to serve, and
     rejects any other value.  The scope
     namespace is deployment-local -- this
     specification neither defines a format nor
     constrains the character set beyond
     requiring UTF-8 CBOR text.
   - 4 = issued_at (CBOR tag-1 epoch-based
     date/time per {{RFC8949}} Section 3.4.2):
     the instant the authority signed the token.
     A conforming issuer MUST encode this as a
     CBOR unsigned integer number of seconds
     since the POSIX epoch; a verifier MUST
     reject a token whose issued_at is not an
     unsigned integer under tag 1 (fractional or
     negative values are rejected).
   - 5 = expires_at (CBOR tag-1 epoch-based
     date/time per {{RFC8949}} Section 3.4.2):
     the instant the token ceases to be
     admissible.  Same encoding constraints as
     issued_at.
   - 6 = token_id (CBOR byte string, 16 bytes):
     a nonce for replay detection.

### Presentation and Verification

The metadata server presents the profile identifier
and the proof bytes together in the takeover
arguments (see {{sec-CHUNK_ESCROW_TAKEOVER}}).  The
data server MUST evaluate the takeover in a fixed
order so that no failure discloses state that a
prior check would have denied:

1. session replay-cache lookup: retransmission of a
   prior request in the current session slot
   returns the cached response;
2. presenter authorization: RPCSEC_GSS presenter
   authentication and credential check
   (NFS4ERR_ACCESS if the caller lacks metadata-server
   role);
3. profile support: unknown proof_profile_id4
   returns NFS4ERR_NOTSUPP;
4. proof verification: the profile's signature and
   payload checks are applied (NFS4ERR_ACCESS on
   any failure -- bad signature, mismatched
   principal, mismatched epoch, mismatched scope,
   token past expires_at, or token_id already in
   the data server's replay cache);
5. epoch compare-and-advance: NFS4ERR_STALE_MDS_EPOCH
   on mismatch, otherwise the epoch and
   epoch_expires_at are advanced atomically per
   {{sec-CHUNK_ESCROW_TAKEOVER}}.

The strict ordering ensures an unauthenticated
caller learns nothing about which profiles the data
server supports or which epoch it currently holds.

Replay-cache scoping (both layers): the NFSv4.1
session replay cache in step 1 is scoped to the
session slot and its lifetime is bounded by session
liveness.  The token_id replay cache in step 4 is
scoped to the (proof_profile_id4, verified issuer)
pair and MUST be sized and expired coherently with
the token's own expires_at, so that a valid token
cannot be replayed after its natural expiry and a
recently-observed token cannot be inadvertently
retired while still admissible.  A data server MAY
persist the token_id replay cache across restart.
Loss of a cache entry (eviction, non-persisted
restart) does not permanently defeat lost-response
recovery: the byte-identical uncertain-completion
recovery path in
{{sec-CHUNK_ESCROW_TAKEOVER-uncertain-completion}}
covers the cache-miss form and returns the same
postcondition-equivalent NFS4_OK when the operation
had already completed.

### Uncertain-Completion Recovery for TAKEOVER {#sec-CHUNK_ESCROW_TAKEOVER-uncertain-completion}

CHUNK_ESCROW_TAKEOVER is the recovery
path a metadata server uses after an incarnation
change; the compare-and-advance semantics make the
successful case observable to the data server, but
the metadata server MAY lose the response to a
successful TAKEOVER (network drop, RPC
retransmission timeout, session loss).  The bare
strict-ordering rules above would rebuff a
byte-identical reissue: either the token_id
replay-cache check at step 4 rejects with
NFS4ERR_ACCESS (the cache still holds the entry) or
the epoch compare-and-advance at step 5 rejects
with NFS4ERR_STALE_MDS_EPOCH (the ordinary path,
because the reissue's ceta_expected_prior_epoch
names the pre-advance epoch that the earlier
successful TAKEOVER has already moved past).  In
either case the metadata server has no way to
distinguish "the prior TAKEOVER succeeded and the
response was lost" from "the proof is invalid."

To close that recovery gap, a data server MUST
accept a byte-identical CHUNK_ESCROW_TAKEOVER
reissue as postcondition-equivalent success when
step 4's signature and payload checks succeed
(signature verifies against the deployment-provisioned
trust anchor; the signed principal,
scope, and epoch match; the token is within its
expires_at window; all per {{sec-proof-profile}}
"Payload map fields"), with the ordinary step-4
"token_id already in the replay cache" rejection
overridden as stated below, and both of the
following hold:

- the reissue's ceta_new_epoch equals the data
  server's currently-recorded metadata-server
  epoch (the takeover the token authorized has
  already completed); and
- the reissue's ceta_expected_prior_epoch is
  strictly less than the reissue's ceta_new_epoch
  (the token names a genuine advance, not a
  no-op).

The recovery rule takes two forms distinguished by
the state of the token_id replay cache at the data
server:

Cache-hit form (ordinary lost-response case):

: the token_id is present in the token_id replay cache.  The
  data server recognizes the
  cached byte-identical decision and returns the
  cached NFS4_OK result; step 5 is not re-executed.
Cache-miss form (applies after eviction or non-persisted restart):

: the token_id is not present in the replay cache.  The data
  server
  treats the presentation as a fresh byte-identical
  proof under the two epoch predicates
  above and does NOT execute step 5 (the epoch is
  already at the post-advance state).

Under these predicates the data server returns
NFS4_OK without side effect: the epoch and
epoch_expires_at are already at the post-advance
state, no state changes, and the second observation
is idempotent.  The rule is safe against a fresh
presentation of an already-used token by a
different party -- a different party would not
present the same proof bytes without stealing the
signer's key material, the token was issued to a
specific principal matched by step 4's principal
check, expiry admissibility windows for successor
principals do not overlap ({{sec-proof-profile}}
"Time-Related Bounds"), and a subsequent
successful TAKEOVER by any party advances the
current epoch past ceta_new_epoch and
disqualifies the reissue on the first predicate
above.

When any predicate fails the data server returns
NFS4ERR_ACCESS or NFS4ERR_STALE_MDS_EPOCH per the
ordinary strict-ordering rule and the metadata
server MUST obtain a fresh incarnation-lease token
from the authority.  A fresh token has a new
token_id and does not collide with the replay
cache; the fresh takeover uses the ordinary
advance form.

### Trust Anchor Provisioning

The verification trust anchor (the public key or
key set the authority's signatures verify against)
is provisioned at each data server at deployment
time.  Key distribution mechanisms (X.509 chain,
JWK set fetch, raw public key push) are deployment
concerns outside the scope of this specification;
rotation is likewise deployment-local.  The wire
format is fully specified so that two independent
implementations sharing the same trust anchor can
interoperate; the trust-anchor bootstrap itself is
not a wire-negotiated step.

### Time-Related Bounds

The token's issued_at MUST NOT be more than
`skew_tolerance` in the future when the data server
evaluates it (deployment-configured; recommend
NTP-consistent, roughly 10 s).  The token's
expires_at is compared strictly: the token becomes
inadmissible at the first instant `now >=
expires_at`.  No skew tolerance is added to the
right edge; the incarnation-lease authority MUST
NOT issue a successor token to a different
metadata-server principal until at least
`prior.expires_at + max_ds_skew_tolerance`, where
max_ds_skew_tolerance is a deployment-configured
bound that MUST equal or exceed the largest
skew_tolerance any data server in the scope is
allowed to use.  This ordering ensures that no
data server admits the prior holder at any instant
after the successor's token becomes admissible.

## checksum4 {#sec-checksum4}

~~~ xdr
   /// typedef uint32_t   checksum_algorithm4;
   ///
   /// const CHECKSUM_ALG_NONE      = 0;
   /// const CHECKSUM_ALG_CRC32     = 1;
   /// const CHECKSUM_ALG_CRC32C    = 2;
   /// const CHECKSUM_ALG_FLETCHER4 = 3;
   /// const CHECKSUM_ALG_SHA256    = 4;
   /// const CHECKSUM_ALG_SHA512    = 5;
   /// const CHECKSUM_ALG_BLAKE3    = 6;
   /// /* Additional values registered with IANA;
   ///    see Section "Checksum Algorithm Registry" in
   ///    the IANA Considerations. */
   ///
   /// struct checksum4 {
   ///     checksum_algorithm4   cs_algorithm;
   ///     opaque                cs_value<64>;
   /// };
~~~
{: #fig-checksum4 title="XDR for checksum4" }

The checksum4 (see {{fig-checksum4}}) is a tagged
checksum value used to detect transport corruption and
on-disk bit rot of chunk payloads.  Every chunk on the
wire and at rest carries a checksum4 alongside its
chunk_owner4.

cs_algorithm:
:  identifies the checksum algorithm.  The values
   listed above are registered by this document; additional
   values are managed by the IANA registry (see
   "Checksum Algorithm Registry" in the IANA
   Considerations section).  CHECKSUM_ALG_NONE indicates
   the deployment relies on transport-layer (TLS, IPsec)
   or storage-layer integrity instead of a protocol-level
   per-chunk checksum.

cs_value:
:  the checksum bytes.  The length is fixed per registered
   algorithm:

   *  CHECKSUM_ALG_NONE: 0 bytes.

   *  CHECKSUM_ALG_CRC32: 4 bytes.

   *  CHECKSUM_ALG_CRC32C: 4 bytes.

   *  CHECKSUM_ALG_FLETCHER4: 32 bytes (four 64-bit
      accumulators, matching the ZFS Fletcher4 layout).

   *  CHECKSUM_ALG_SHA256: 32 bytes.

   *  CHECKSUM_ALG_SHA512: 64 bytes.

   *  CHECKSUM_ALG_BLAKE3: 32 bytes (BLAKE3 standard
      output length).

   A checksum4 whose cs_value length does not match the
   registered length for cs_algorithm MUST be rejected
   with NFS4ERR_INVAL.

Coverage:
:  Each algorithm other than CHECKSUM_ALG_NONE covers a canonical
   header immediately followed by the raw chunk payload. The header
   representation depends on whether the checksum belongs to a write
   request, a stored generation, or a read response. The rules below
   apply to every registered algorithm.

A canonical header concatenates the XDR encodings {{RFC4506}} of
its listed fields in the listed order. It includes each header
field's XDR length words and alignment padding. Within checksum4,
cs_algorithm and the cs_value length retain their actual values;
only the cs_value data bytes are replaced by zeros. Its length is
the registered length for that algorithm.

The payload contributes exactly effective_len raw bytes after the
header. Its XDR opaque length word and alignment padding are not
included. No other operation fields or array framing are included.
These canonical representations define checksum input; they do not
prescribe an implementation's on-disk byte layout.

For each chunk at position i in CHUNK_WRITE, the client computes
the request checksum using these header fields, in order:

1. write_chunk_guard4: cwa_guard, including cwg_check and, only when
   TRUE, the expected prior cwg_guard. This is the request condition,
   not the guard that the data server will assign to the new chunk.
2. chunk_owner4: the full owner triple constructed from
   cwa_cohort_id, cwa_client_id, and `cwa_co_ids[i]`.
3. uint32_t: cwa_payload_id.
4. uint32_t: effective_len, the actual number of payload bytes in
   this chunk, including a possibly short final chunk.
5. checksum4: this chunk's `cwa_checksums[i]`, with cs_value zeroed
   as described above.

For CHUNK_WRITE_REPAIR, the request header uses cwg_check = FALSE
with no cwg_guard, followed by the corresponding cwra_ owner,
payload identifier, effective length, and checksum fields. The
request representation is therefore defined even when the writer
has not observed the current guard.

For a stored generation, the header fields are, in order:

1. chunk_guard4: the guard assigned when that generation was
   accepted by the data server.
2. chunk_owner4: that generation's full owner triple.
3. uint32_t: that generation's payload identifier.
4. uint32_t: effective_len, the actual stored payload byte count.
5. checksum4: that generation's checksum with cs_value zeroed.

The data server MUST validate a supplied request checksum before
accepting the chunk. It then assigns the generation's guard and
computes a separate stored checksum over the stored representation.
The stored checksum MUST cover the generation's accepted guard,
owner, payload identifier, length, and payload as one consistent
snapshot. A change to any covered stored field requires an atomic
update of its checksum. Later changes to current CAS state or lock
state alone do not alter a retained generation's covered fields.

On CHUNK_READ, the data server MUST validate a stored generation
against its persisted checksum before using it to construct a
successful data response. A failed persisted check follows
{{sec-NFS4ERR_PAYLOAD_NOT_ATOMIC}}; computing a new response checksum
cannot substitute for that validation.

The response uses the stored-header serialization above with the
fields actually returned: cr_guard, cr_owner, cr_payload_id,
cr_effective_len, and cr_checksum with cs_value zeroed, followed by
cr_chunk. The data server computes cr_checksum over that response
representation. The client verifies the same representation before
using the returned data. The current CAS state in cr_guard can differ
from the stored guard of the COMMITTED generation whose bytes are
returned; the response checksum covers the transmitted cr_guard.

An EMPTY chunk has no persisted generation to validate. Its
synthetic NFS4ERR_NOENT response is checksummed directly using the
response representation and the zero-filled payload specified in
{{sec-CHUNK_READ}}. Checksum and data-header fields in other
per-chunk error entries do not identify verified data and MUST be
ignored by the client.

CHECKSUM_ALG_NONE carries an empty cs_value and performs no
protocol-level checksum computation or validation. The generation
and response metadata rules still apply.

The checksum algorithm for a given file is selected by
the metadata server at LAYOUTGET time and carried in
the layout (see {{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}).  A client that
does not implement the algorithm a layout names returns
the layout with NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED
({{sec-NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED}}); the
metadata server may then offer a layout with a
different algorithm.

# New NFSv4.2 Operations {#sec-new-ops}

~~~ xdr
   ///
   /// /* New operations for Erasure Coding start here */
   ///
   ///  OP_CHUNK_COMMIT        = 78,
   ///  OP_CHUNK_ERROR         = 79,
   ///  OP_CHUNK_FINALIZE      = 80,
   ///  OP_CHUNK_HEADER_READ   = 81,
   ///  OP_CHUNK_LOCK          = 82,
   ///  OP_CHUNK_READ          = 83,
   ///  OP_CHUNK_REPAIRED      = 84,
   ///  OP_CHUNK_ROLLBACK      = 85,
   ///  OP_CHUNK_UNLOCK        = 86,
   ///  OP_CHUNK_WRITE         = 87,
   ///  OP_CHUNK_WRITE_REPAIR  = 88,
   ///
   /// /* metadata-server-side escrow control-plane operations */
   ///
   ///  OP_CHUNK_ESCROW_INSTALL   = 92,
   ///  OP_CHUNK_ESCROW_RELEASE   = 93,
   ///  OP_CHUNK_ESCROW_ENUMERATE = 94,
   ///  OP_CHUNK_ESCROW_TAKEOVER  = 95,
   ///
~~~
{: #fig-ops-xdr title="Operations XDR" }

The following amendment blocks extend the nfs_argop4 and
nfs_resop4 dispatch unions defined in {{RFC7863}} with arms for
each of the new operations defined in this document.  A consumer
that combines this document's extracted XDR with the RFC 7863
XDR applies these amendments at the union's extension point.

~~~ xdr
   /// /* nfs_argop4 amendment block */
   ///
   /// case OP_CHUNK_COMMIT: CHUNK_COMMIT4args opchunkcommit;
   /// case OP_CHUNK_ERROR: CHUNK_ERROR4args opchunkerror;
   /// case OP_CHUNK_FINALIZE: CHUNK_FINALIZE4args opchunkfinalize;
   /// case OP_CHUNK_HEADER_READ:
   ///     CHUNK_HEADER_READ4args opchunkheaderread;
   /// case OP_CHUNK_LOCK: CHUNK_LOCK4args opchunklock;
   /// case OP_CHUNK_READ: CHUNK_READ4args opchunkread;
   /// case OP_CHUNK_REPAIRED: CHUNK_REPAIRED4args opchunkrepaired;
   /// case OP_CHUNK_ROLLBACK: CHUNK_ROLLBACK4args opchunkrollback;
   /// case OP_CHUNK_UNLOCK: CHUNK_UNLOCK4args opchunkunlock;
   /// case OP_CHUNK_WRITE: CHUNK_WRITE4args opchunkwrite;
   /// case OP_CHUNK_WRITE_REPAIR:
   ///     CHUNK_WRITE_REPAIR4args opchunkwriterepair;
   /// case OP_CHUNK_ESCROW_INSTALL:
   ///     CHUNK_ESCROW_INSTALL4args opchunkescrowinstall;
   /// case OP_CHUNK_ESCROW_RELEASE:
   ///     CHUNK_ESCROW_RELEASE4args opchunkescrowrelease;
   /// case OP_CHUNK_ESCROW_ENUMERATE:
   ///     CHUNK_ESCROW_ENUMERATE4args opchunkescrowenumerate;
   /// case OP_CHUNK_ESCROW_TAKEOVER:
   ///     CHUNK_ESCROW_TAKEOVER4args opchunkescrowtakeover;
~~~
{: #fig-nfs_argop4-amend title="nfs_argop4 amendment block"}

~~~ xdr
   /// /* nfs_resop4 amendment block */
   ///
   /// case OP_CHUNK_COMMIT: CHUNK_COMMIT4res opchunkcommit;
   /// case OP_CHUNK_ERROR: CHUNK_ERROR4res opchunkerror;
   /// case OP_CHUNK_FINALIZE: CHUNK_FINALIZE4res opchunkfinalize;
   /// case OP_CHUNK_HEADER_READ:
   ///     CHUNK_HEADER_READ4res opchunkheaderread;
   /// case OP_CHUNK_LOCK: CHUNK_LOCK4res opchunklock;
   /// case OP_CHUNK_READ: CHUNK_READ4res opchunkread;
   /// case OP_CHUNK_REPAIRED: CHUNK_REPAIRED4res opchunkrepaired;
   /// case OP_CHUNK_ROLLBACK: CHUNK_ROLLBACK4res opchunkrollback;
   /// case OP_CHUNK_UNLOCK: CHUNK_UNLOCK4res opchunkunlock;
   /// case OP_CHUNK_WRITE: CHUNK_WRITE4res opchunkwrite;
   /// case OP_CHUNK_WRITE_REPAIR:
   ///     CHUNK_WRITE_REPAIR4res opchunkwriterepair;
   /// case OP_CHUNK_ESCROW_INSTALL:
   ///     CHUNK_ESCROW_INSTALL4res opchunkescrowinstall;
   /// case OP_CHUNK_ESCROW_RELEASE:
   ///     CHUNK_ESCROW_RELEASE4res opchunkescrowrelease;
   /// case OP_CHUNK_ESCROW_ENUMERATE:
   ///     CHUNK_ESCROW_ENUMERATE4res opchunkescrowenumerate;
   /// case OP_CHUNK_ESCROW_TAKEOVER:
   ///     CHUNK_ESCROW_TAKEOVER4res opchunkescrowtakeover;
~~~
{: #fig-nfs_resop4-amend title="nfs_resop4 amendment block"}

Operations 78 through 88 (the CHUNK operations) are sent by
clients to storage devices on the data path.  Operations 89
through 91 (TRUST_STATEID, REVOKE_STATEID, BULK_REVOKE_STATEID)
and operations 92 through 95 (CHUNK_ESCROW_INSTALL,
CHUNK_ESCROW_RELEASE, CHUNK_ESCROW_ENUMERATE,
CHUNK_ESCROW_TAKEOVER) are sent by the metadata server to
storage devices on the metadata-server-to-data-server control session (see
{{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}); they MUST NOT be sent by
pNFS clients.  The escrow control-plane operations (92 through
95) are available on the metadata-server-to-data-server control session under either
loose- or tight coupling deployment; the tight coupling section
is cited for its description of the session itself, not to
restrict availability to the tight coupling profile.

All client CHUNK operations require an active flexible file v2
layout and its selected filehandle/data-stateid pair. Admission
follows the selected coupling model:

- Loose entries use the anonymous stateid and a deliberately
  configured synthetic-credential file-access context. The data
  server MUST check the synthetic credentials and file permissions before any
  data or chunk-state access. CHUNK_READ, CHUNK_HEADER_READ, and
  CHUNK_ERROR require read access; other client CHUNK operations
  require write access. Missing trust registration is not an error
  for this model, and NFS4ERR_TRUST_REQUIRED MUST NOT be returned.
- Trusted entry admission and recovery follow
  {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}. Authorization-state loss can
  return NFS4ERR_TRUST_REQUIRED before any operation side effect;
  known invalid, expired, or revoked grants return NFS4ERR_BAD_STATEID.
- Backend-only entries use their backend authorization, registration,
  and failure rules.

The data server MUST determine the permitted authorization model
from its configured filehandle/access context. It MUST NOT fall back
to anonymous or synthetic-credential access after a trusted or backend
stateid fails validation. If a file is offered through multiple models,
the contexts MUST remain distinguishable so one model cannot bypass
another's admission checks.

All models enforce owner/guard consistency, chunk lock and custody
rules, and private visibility under the originating context in
{{sec-system-model-retention-scope}}. An owner triple or writer tag
is not a substitute for the selected model's access checks.

The chunk envelope's atomicity, integrity, and lock-continuity rules
operate within the selected control model's authorization. A missing
registration is not evidence that a caller previously held a valid
grant. {{sec-system-model-chunk-not-block}} distinguishes CHUNK
operations from a generic block I/O interface.

   | Operation              | Number | Target Server     | Description |
   | ---
   | CHUNK_COMMIT           | 78     | data server (client)       | {{sec-CHUNK_COMMIT}} |
   | CHUNK_ERROR            | 79     | data server (client)       | {{sec-CHUNK_ERROR}} |
   | CHUNK_FINALIZE         | 80     | data server (client)       | {{sec-CHUNK_FINALIZE}} |
   | CHUNK_HEADER_READ      | 81     | data server (client)       | {{sec-CHUNK_HEADER_READ}} |
   | CHUNK_LOCK             | 82     | data server (client)       | {{sec-CHUNK_LOCK}} |
   | CHUNK_READ             | 83     | data server (client)       | {{sec-CHUNK_READ}} |
   | CHUNK_REPAIRED         | 84     | data server (client)       | {{sec-CHUNK_REPAIRED}} |
   | CHUNK_ROLLBACK         | 85     | data server (client)       | {{sec-CHUNK_ROLLBACK}} |
   | CHUNK_UNLOCK           | 86     | data server (client)       | {{sec-CHUNK_UNLOCK}} |
   | CHUNK_WRITE            | 87     | data server (client)       | {{sec-CHUNK_WRITE}} |
   | CHUNK_WRITE_REPAIR     | 88     | data server (client)       | {{sec-CHUNK_WRITE_REPAIR}} |
   | TRUST_STATEID          | 89     | data server (metadata server control)  | {{sec-TRUST_STATEID}} |
   | REVOKE_STATEID         | 90     | data server (metadata server control)  | {{sec-REVOKE_STATEID}} |
   | BULK_REVOKE_STATEID    | 91     | data server (metadata server control)  | {{sec-BULK_REVOKE_STATEID}} |
   | CHUNK_ESCROW_INSTALL   | 92     | data server (metadata server control)  | {{sec-CHUNK_ESCROW_INSTALL}} |
   | CHUNK_ESCROW_RELEASE   | 93     | data server (metadata server control)  | {{sec-CHUNK_ESCROW_RELEASE}} |
   | CHUNK_ESCROW_ENUMERATE | 94     | data server (metadata server control)  | {{sec-CHUNK_ESCROW_ENUMERATE}} |
   | CHUNK_ESCROW_TAKEOVER  | 95     | data server (metadata server control)  | {{sec-CHUNK_ESCROW_TAKEOVER}} |
{: #tbl-protocol-ops title="Protocol OPs"}

## Bounds on Chunk-Operation Arrays {#sec-chunk-op-bounds}

The chunk-lifecycle operations (CHUNK_WRITE, CHUNK_WRITE_REPAIR,
CHUNK_READ, CHUNK_FINALIZE, CHUNK_COMMIT, CHUNK_ROLLBACK,
CHUNK_LOCK, CHUNK_UNLOCK, CHUNK_ERROR, CHUNK_REPAIRED,
CHUNK_HEADER_READ) carry variable-length arrays of chunks,
owners, status codes, checksums, and payloads.  To bound
allocation and to guarantee that a valid request always has an
encodable response, this document defines the following
protocol maxima:

~~~ xdr
   ///
   /// const CHUNK_MAX_CHUNKS_PER_OP     = 4096;
   /// const CHUNK_MAX_PAYLOAD_BYTES     = 4194304;
   /// const CHUNK_MAX_CHECKSUMS_PER_OP  = 4096;
   /// const CHUNK_MAX_OWNERS_PER_OP     = 4096;
   /// const CHUNK_MAX_STATUS_PER_OP     = 4096;
   ///
~~~
{: #fig-chunk-op-bounds title="Chunk-operation array maxima" }

`CHUNK_MAX_CHUNKS_PER_OP` is the maximum number of chunks
addressed by a single CHUNK_WRITE, CHUNK_WRITE_REPAIR,
CHUNK_READ, CHUNK_FINALIZE, CHUNK_COMMIT, CHUNK_ROLLBACK, or
CHUNK_LOCK request; it bounds cwa_co_ids, cra_ranges, cca_chunks,
cfa_chunks, cra_chunks (CHUNK_ROLLBACK), and the equivalent
arrays in the other operations.  `CHUNK_MAX_PAYLOAD_BYTES`
bounds the aggregate opaque payload (cwa_chunks, cwra_chunks,
and the concatenated cr_chunk bytes returned in
CHUNK_READ4resok).  `CHUNK_MAX_CHECKSUMS_PER_OP`,
`CHUNK_MAX_OWNERS_PER_OP`, and `CHUNK_MAX_STATUS_PER_OP` bound
the applicable per-chunk argument and result arrays. Argument-array
cardinality follows each operation's definition, including its
permitted empty checksum array.

The nominal chunk payload size in cwa_chunk_size or cwra_chunk_size
MUST be at least one byte and MUST NOT exceed CHUNK_MAX_PAYLOAD_BYTES.
The metadata server MUST choose new chunk-file geometries within this
range. The bound applies to the nominal payload size used for chunk
indexing, even when the request carries only a shorter final chunk.
It does not constrain an implementation's physical record size,
metadata overhead, or on-disk layout.

A data server MUST reject an out-of-range nominal chunk size with
NFS4ERR_INVAL before chunk-count arithmetic, allocation, or mutation.
Such rejection MUST leave any existing file's bytes, nominal chunk
size, and chunk-coordinate mapping unchanged. Retaining a file with
an older, larger nominal chunk size does not permit that size in a
new CHUNK_WRITE or CHUNK_WRITE_REPAIR request. An implementation
MUST NOT silently resize or reinterpret an existing file to satisfy
this bound; a change of its chunk geometry requires an explicit
migration.

For operations whose NFS4_OK result contains one outcome per requested
chunk, every co-indexed result array MUST contain one entry for every
requested chunk. This includes entries whose per-chunk status reports
a failure. A count of successfully processed chunks, such as cwr_count,
does not shorten those arrays. Read operations retain their specified
returned-count and end-of-file rules.

The result union's top-level status selects the reply arm. When the
selected arm is void, the server MUST encode no operation-specific
result fields after that status. There are no arrays or encoded
zero-length array counts in that arm. The full-cardinality requirement
applies to per-chunk failures within an NFS4_OK reply, not to a
whole-operation error selecting a void arm.

An error arm that explicitly carries a result retains that result;
for example, NFS4ERR_CHUNK_LOCKED in CHUNK_LOCK carries clr_owner.
The separate per-range response contract of CB_CHUNK_REPAIR is
specified in {{sec-CB_CHUNK_REPAIR}}.

A data server MUST reject a request whose array length exceeds
any of these maxima with NFS4ERR_INVAL before performing any
mutation.  A data server MUST also verify, before performing
any mutation, that the response it will construct fits within
the session's negotiated `ca_maxresponsesize` ({{Section 18.36 of
RFC8881}}) and that its aggregate chunk payload does not exceed
CHUNK_MAX_PAYLOAD_BYTES; if the mandatory response arrays (per-chunk status,
per-chunk owner, per-chunk checksum, and payload where applicable)
would exceed `ca_maxresponsesize`, the data server MUST reject with
NFS4ERR_REP_TOO_BIG and MUST NOT partially process the request.
The size calculation includes the whole COMPOUND reply and its RPC
and COMPOUND overhead, as specified in {{Section 2.10.6.4 of RFC8881}}.
Read operations can instead return a permitted short prefix when
that prefix fits. If even one otherwise valid entry cannot fit,
they return NFS4ERR_REP_TOO_BIG. In this document, that status also
reports a first outstanding chunk that cannot be represented within
the protocol's CHUNK_MAX_PAYLOAD_BYTES ceiling, even when the session
could accept a larger response. Increasing the session budget does
not remove this protocol ceiling. The client splits a batch when
multiple entries exceed either response bound.

Short processing (a data server returning fewer chunks than
requested at its discretion) is NOT permitted for the
lifecycle operations because the co-indexed result arrays would
lose positional correlation.  A data server that cannot process
all requested chunks MUST reject the entire request rather than
partially serve it.  The rejection uses one of the errors
already defined for the two capacity-limit paths above --
NFS4ERR_INVAL when the request array length exceeds a
CHUNK_MAX_* bound, NFS4ERR_REP_TOO_BIG when the response would
exceed the session-negotiated ca_maxresponsesize
({{Section 18.36 of RFC8881}}) or protocol reply-payload ceiling,
or NFS4ERR_DELAY when the data
server is out of transient resources to process the requested
batch -- and the entire request is a no-op with respect to
mutation.

This short-processing prohibition does not apply to CHUNK_READ.
Its short-prefix and client-continuation rules are specified in
{{sec-CHUNK_READ}}.

On receiving any of these rejections, a client that wishes to
retry SHOULD halve the batch size and retry, subject to the
static maxima in {{fig-chunk-op-bounds}} and the session's
ca_maxresponsesize.  A client that has already reduced the
batch to a single chunk and continues to see the rejection
MUST escalate via LAYOUTERROR rather than retry unbounded.

## Operation 78: CHUNK_COMMIT - Activate Cached Chunk Data {#sec-CHUNK_COMMIT}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_COMMIT4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4        cca_stateid;
   ///     offset4         cca_offset;
   ///     count4          cca_count;
   ///     chunk_owner4    cca_chunks<>;
   /// };
~~~
{: #fig-CHUNK_COMMIT4args title="XDR for CHUNK_COMMIT4args" }

### RESULTS

~~~ xdr
   /// struct CHUNK_COMMIT4resok {
   ///     verifier4       ccr_writeverf;
   ///     nfsstat4        ccr_status<>;
   /// };
~~~
{: #fig-CHUNK_COMMIT4resok title="XDR for CHUNK_COMMIT4resok" }

~~~ xdr
   /// union CHUNK_COMMIT4res switch (nfsstat4 ccr_status) {
   ///     case NFS4_OK:
   ///         CHUNK_COMMIT4resok   ccr_resok4;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_COMMIT4res title="XDR for CHUNK_COMMIT4res" }

### DESCRIPTION

The CHUNK_COMMIT operation is based upon the NFSv4.1 COMMIT
operation (see {{Section 18.3 of RFC8881}}) and similarly
commits previously written data to stable storage on the
regular file identified by the current filehandle, with the
difference that CHUNK_COMMIT operates on the chunk
coordinate system used by Flexible File Version 2 layouts
rather than on the byte coordinate system, and that
CHUNK_COMMIT advances each named chunk through the chunk
state machine from FINALIZED to COMMITTED
({{fig-chunk-state-machine}}) rather than acting on a byte
range without a state-machine context.

The client provides cca_offset and cca_count to bound the
chunk range, and cca_chunks to name the specific
(chunk_owner4) generations within that range to commit:

cca_offset:
:  starting chunk index in the file (not a byte offset).

cca_count:
:  number of chunks the range covers, starting at
   cca_offset.  When cca_count is zero, the client MUST
   also supply an empty cca_chunks array, and the data
   server returns NFS4_OK with an empty ccr_status array.
   A cca_offset beyond the data server's highest chunk
   with a non-zero cca_count is not itself an error at the
   operation level: the data server evaluates each
   cca_chunks entry per its normal per-entry rules and
   returns the co-indexed ccr_status.

cca_chunks:
:  an array of chunk_owner4 entries
   ({{fig-chunk_owner4}}) naming the specific generations to
   commit.  For each entry the data server looks up the
   chunk index it associated with the complete
   owner triple when the
   client wrote it via CHUNK_WRITE or
   CHUNK_WRITE_REPAIR.  That recorded chunk index MUST
   lie in [cca_offset, cca_offset + cca_count); if the
   triple does not match any recorded owner association
   on this data server for this file, or the recorded
   chunk index lies outside the requested range, the
   entry is rejected with NFS4ERR_INVAL in the
   corresponding ccr_status slot.  The reserved sentinels
   CHUNK_GUARD_CLIENT_ID_NONE and CHUNK_GUARD_CLIENT_ID_MDS
   MUST NOT appear as the co_client_id of any cca_chunks
   entry; see {{sec-chunk_guard_none}} and
   {{sec-chunk_guard_mds}}.

cca_offset and cca_count are NOT redundant with
cca_chunks: the owner triples in cca_chunks name specific
generations (which the data server correlates via its
recorded owner-to-index association), while cca_offset
and cca_count bound the intended chunk-index scope of the
operation.  A chunk index MAY have multiple persisted
generations at the moment CHUNK_COMMIT arrives -- an
older COMMITTED generation retained for the rollback
invariant ({{sec-system-model-consistency}}) alongside a
newer FINALIZED successor.  cca_chunks selects which
owner triple to advance to
COMMITTED at each affected index; cca_offset and
cca_count let the data server reject malformed requests
that name generations whose recorded chunk index lies
outside the intended commit window.

The CHUNK_COMMIT result reports the outcome per chunk in
the same order as cca_chunks:

ccr_writeverf:
:  a verifier identifying the data server's incarnation
   at the time the commit completed.  A client compares
   ccr_writeverf to the cwr_writeverf returned by the
   prior CHUNK_WRITE to detect a
   data server restart that lost UNSTABLE4 writes
   between the write and the commit; on a mismatch the
   client MUST re-issue the CHUNK_WRITE before any
   committed bytes are considered durable.
   ccr_writeverf changes on every data server restart
   that loses uncommitted state.

ccr_status:
:  per-chunk commit status, one entry per cca_chunks
   entry, co-indexed.  NFS4_OK indicates that the named
   chunk is COMMITTED on return.  Other per-entry
   failure codes are described in
   "Interaction with CHUNK_FINALIZE" and "Interaction
   with a Locked Chunk" below.  The top-level
   CHUNK_COMMIT status is NFS4_OK as long as the data
   server could evaluate each cca_chunks entry;
   per-chunk failures are reported in ccr_status rather
   than by failing the whole operation.  The top-level
   status returns a non-OK code only when the request
   could not be evaluated at all.

A client presents the selected file-info pair's data authorization
stateid in cca_stateid. Admission for CHUNK_COMMIT follows the selected coupling
model and private-ownership rules in {{sec-new-ops}}. This explicit field also
supplies authorization when the operation is sent in its own compound.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

#### Interaction with CHUNK_FINALIZE

CHUNK_COMMIT transitions a chunk from FINALIZED to COMMITTED
(see {{sec-system-model-chunk-state}}).  A chunk MUST have
previously been transitioned from PENDING to FINALIZED via
CHUNK_FINALIZE before CHUNK_COMMIT is accepted:

-  If the target chunk is PENDING (i.e., the writer never
   issued CHUNK_FINALIZE), the data server MUST reject the
   CHUNK_COMMIT entry for that chunk with
   NFS4ERR_PAYLOAD_NOT_ATOMIC in the corresponding
   ccr_status slot.  The writer is expected to either issue
   CHUNK_FINALIZE to advance the state or CHUNK_ROLLBACK to
   abandon the PENDING generation.

-  If the target chunk is EMPTY (no generation to commit), the
   data server MUST reject with NFS4ERR_PAYLOAD_NOT_ATOMIC
   for that chunk.

The two rejection cases above share the error code because
the client's local bookkeeping distinguishes them without
requiring the data server to differentiate.  A client with
intact local state that recognizes it holds a PENDING
generation for the chunk calls CHUNK_FINALIZE; a client with
no local record calls CHUNK_HEADER_READ to inspect the
chunk's actual state (owner triple, disposition) and
reconcile from there.

-  If the target chunk is already COMMITTED at the generation
   identified by the cca_chunks entry's owner triple, the
   CHUNK_COMMIT is idempotent and MUST succeed.  Idempotence
   preserves the NFSv4 COMMIT contract for duplicate-request
   retransmission.

-  If the target chunk is FINALIZED at a different generation
   than the one named in the cca_chunks entry, the data server
   MUST reject with NFS4ERR_CHUNK_GUARDED.  A client that sees
   this has lost a race and SHOULD re-read the chunk (see
   {{sec-chunk_guard4}}).

#### Pipelining Considerations

The three-step CHUNK_WRITE -> CHUNK_FINALIZE -> CHUNK_COMMIT
sequence MAY be pipelined within a single NFSv4.2 compound
(see {{Section 12.8 of RFC8881}}) in single writer mode, where
no other writer can race the client's per-chunk transitions
and the CHUNK_WRITE per-block status array reports only
local-failure cases (NFS4ERR_NOSPC, NFS4ERR_IO, and so on).

Same-compound pipelining is NOT RECOMMENDED in multiple-writer
mode.  CHUNK_WRITE reports per-block outcomes in cwr_block_status
({{sec-CHUNK_WRITE}}); a partial-success outcome (some chunks
accepted, others rejected with NFS4ERR_CHUNK_GUARDED on a lost
race) leaves the client without an opportunity to react before
a same-compound CHUNK_FINALIZE / CHUNK_COMMIT proceeds against
whichever chunks happen to be PENDING.  The compound-level
status is NFS4_OK in this case because per-block failures are
reported in the per-op status array rather than as a compound-level
error, so NFSv4 compound short-circuit ({{Section 2.10.6.4 of
RFC8881}}) does not stop the trailing ops. In multiple-writer mode,
before issuing CHUNK_FINALIZE for a cohort, the client MUST inspect
every per-block
status from every CHUNK_WRITE for that cohort across the participating
data servers and follow the recovery rules in {{sec-chunk_guard4}}.

For pipelines in multiple-writer mode, the recommended pattern
staggers the three steps across compounds. Each label below (a, b,
c, and d) names an independent cohort. Before advancing one cohort,
the client has inspected the preceding operation's results for every
member of that cohort across the participating data servers:

~~~
Compound A:  SEQUENCE PUTFH CHUNK_WRITE(a)
Compound B:  SEQUENCE PUTFH CHUNK_WRITE(b) CHUNK_FINALIZE(a)
Compound C:  SEQUENCE PUTFH CHUNK_WRITE(c) CHUNK_FINALIZE(b)
                              CHUNK_COMMIT(a)
Compound D:  SEQUENCE PUTFH CHUNK_WRITE(d) CHUNK_FINALIZE(c)
                              CHUNK_COMMIT(b)
...
~~~
{: #fig-staggered-chunk-pipeline title="Staggered three-stage chunk pipeline (multiple-writer mode)"}

In each compound, CHUNK_WRITE starts an independent cohort while
CHUNK_FINALIZE or CHUNK_COMMIT advances an earlier cohort whose
preceding results have been inspected. The client MUST NOT advance
part of a cohort while another CHUNK_WRITE result for that same
cohort remains outstanding. A guard loss requires the client to
stop advancing the entire affected cohort and roll back its accepted
writes across the data servers under {{sec-chunk_guard4}}. Other
failures follow their status-specific recovery rules; a rejected
write is not eligible for subsequent FINALIZE or COMMIT.

This pattern adds two compounds of latency between a cohort's
write and its commit (one for the FINALIZE wait, one for the
COMMIT wait) and provides the required result-inspection points.
It does not add multi-chunk atomicity beyond the guarantees in
{{sec-system-model-consistency}}.

#### Interaction with a Locked Chunk

When a chunk is locked via CHUNK_LOCK (see {{sec-CHUNK_LOCK}}),
CHUNK_COMMIT is permitted only when the submitter owns the
lock -- that is, when the stateid carried on the compound
matches the lock holder's stateid (or is an
CHUNK_LOCK_FLAGS_ADOPT-transferred continuation):

-  The owning writer MAY issue CHUNK_COMMIT; the chunk
   transitions from FINALIZED to COMMITTED normally.

-  A non-owning client MUST receive NFS4ERR_CHUNK_LOCKED in
   the corresponding ccr_status slot.  The chunk's state is
   not changed.

-  During repair, the metadata-server escrow owner
   (CHUNK_GUARD_CLIENT_ID_MDS, see {{sec-chunk_guard_mds}})
   holds the lock while the repair actor adopts it via
   CHUNK_LOCK_FLAGS_ADOPT.  CHUNK_COMMIT during the escrow
   window is permitted only to the holder of the adopted
   lock.

This rule is what {{sec-system-model-consistency}} calls
"lock continuity across revocation": the COMMIT privilege
follows the lock without gaps in which a non-owner could race.

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  every named chunk transitioned to COMMITTED.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to commit on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_DELAY:
:  the data server is temporarily unable to process
   the request.

NFS4ERR_FHEXPIRED:
:  the current filehandle has expired.

NFS4ERR_INVAL:
:  arguments named chunks outside the file's mirror
   set or in a non-atomic state.

NFS4ERR_IO:
:  an I/O error occurred while persisting the commit.

NFS4ERR_NOTSUPP:
:  the data server does not implement CHUNK_COMMIT.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

NFS4ERR_STALE:
:  the current filehandle no longer identifies a
   valid file.

## Operation 79: CHUNK_ERROR - Report Error on Cached Chunk Data {#sec-CHUNK_ERROR}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_ERROR4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4        cea_stateid;
   ///     offset4         cea_offset;
   ///     count4          cea_count;
   ///     nfsstat4        cea_error;
   ///     chunk_owner4    cea_owner;
   /// };
~~~
{: #fig-CHUNK_ERROR4args title="XDR for CHUNK_ERROR4args" }

### RESULTS

~~~ xdr
   /// struct CHUNK_ERROR4res {
   ///     nfsstat4        cer_status;
   /// };
~~~
{: #fig-CHUNK_ERROR4res title="XDR for CHUNK_ERROR4res" }

### DESCRIPTION

CHUNK_ERROR allows a client that has detected corruption or
inconsistency in a chunk to report the condition to the data
server, so that the data server can mark the affected chunks
as errored.  Errored chunks are excluded from subsequent
CHUNK_READ responses until they are repaired via
CHUNK_WRITE_REPAIR and the
repair is confirmed via CHUNK_REPAIRED.

CHUNK_ERROR has no direct analog in {{RFC8881}}.  The closest
parallel is LAYOUTERROR ({{Section 15.6 of RFC7862}}), which
reports layout-level errors to the metadata server.
CHUNK_ERROR is the data-path counterpart: it reports a
chunk-level integrity finding directly to the data server so
that the corrupted chunks are quarantined before the
metadata server has had time to coordinate repair.  A client
SHOULD issue CHUNK_ERROR to the data server holding the bad
chunks before issuing LAYOUTERROR to the metadata server.

The client provides:

cea_stateid:
:  the data authorization stateid the metadata server granted for
   this file.  For trusted coupling, admission and
   missing-registration errors follow {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

cea_offset:
:  starting chunk index of the affected range (not a byte
   offset).

cea_count:
:  number of chunks the affected range covers, starting at
   cea_offset.

cea_error:
:  the nfsstat4 error code that describes the integrity
   finding.  Typical values include
   NFS4ERR_PAYLOAD_NOT_ATOMIC (the chunk's persisted checksum
   or guard did not match the value the client expected),
   NFS4ERR_IO (the client's CHUNK_READ returned an I/O
   error from this data server), and NFS4ERR_INVAL (the
   chunk's chunk_owner4 did not match the expected
   generation across mirrors).  The data server MAY record
   the supplied error code in operator logs but does not
   otherwise interpret it; the chunk-level effect (mark
   errored) is the same for any cea_error value.

cea_owner:
:  the chunk_owner4 ({{fig-chunk_owner4}}) the client read
   when it observed the error, so the data server can
   record which owner triple generation was
   reported as corrupted.  The reserved sentinels
   CHUNK_GUARD_CLIENT_ID_NONE and
   CHUNK_GUARD_CLIENT_ID_MDS MUST NOT appear in
   cea_owner; see {{sec-chunk_guard_none}} and
   {{sec-chunk_guard_mds}}.

CHUNK_ERROR returns a single top-level status in cer_status;
there is no per-chunk status array because the data server
either accepts the report for the whole range or returns a
top-level error.  Once a CHUNK_ERROR has been accepted, the
affected chunks transition into the errored state described
in {{sec-system-model-chunk-state}}; subsequent CHUNK_READ
operations against those chunks return
NFS4ERR_PAYLOAD_NOT_ATOMIC in the per-chunk cr_status slot
until a successful CHUNK_REPAIRED sequence clears the
errored flag.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the client's chunk error report has been recorded.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to report errors on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_INVAL:
:  the reported chunk range or error code was not
   recognized.

NFS4ERR_NOTSUPP:
:  the data server does not implement CHUNK_ERROR.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

## Operation 80: CHUNK_FINALIZE - Transition Chunks from Pending to Finalized {#sec-CHUNK_FINALIZE}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_FINALIZE4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4        cfa_stateid;
   ///     offset4         cfa_offset;
   ///     count4          cfa_count;
   ///     chunk_owner4    cfa_chunks<>;
   /// };
~~~
{: #fig-CHUNK_FINALIZE4args title="XDR for CHUNK_FINALIZE4args" }

### RESULTS

~~~ xdr
   /// struct CHUNK_FINALIZE4resok {
   ///     verifier4       cfr_writeverf;
   ///     nfsstat4        cfr_status<>;
   /// };
~~~
{: #fig-CHUNK_FINALIZE4resok title="XDR for CHUNK_FINALIZE4resok" }

~~~ xdr
   /// union CHUNK_FINALIZE4res switch (nfsstat4 cfr_status) {
   ///     case NFS4_OK:
   ///         CHUNK_FINALIZE4resok   cfr_resok4;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_FINALIZE4res title="XDR for CHUNK_FINALIZE4res" }

### DESCRIPTION

CHUNK_FINALIZE transitions chunks from the PENDING state (set
by CHUNK_WRITE, see {{sec-CHUNK_WRITE}}) to the FINALIZED
state in the chunk state machine ({{fig-chunk-state-machine}}).
A FINALIZED chunk is visible on the owning stateid for reads
({{sec-system-model-consistency}}) and is eligible for
CHUNK_COMMIT; the FINALIZED transition
is the writer's signal that it will issue no further
CHUNK_WRITEs for the named owner triple
generation of each chunk.

CHUNK_FINALIZE has no direct analog in {{RFC8881}}: the COMMIT
operation in {{Section 18.3 of RFC8881}} combines the "no more
writes" signal and the "make durable and globally visible"
step into one operation; the Flexible File Version 2 chunk
lifecycle separates them so a writer in multiple-writer mode
can validate the per-chunk acceptance status reported by
CHUNK_WRITE before committing any chunk to durable storage
(see "Pipelining Considerations" in
{{sec-CHUNK_COMMIT}}).

The client provides cfa_offset and cfa_count to bound the
chunk range, and cfa_chunks to name the specific
(chunk_owner4) generations within that range to finalize:

cfa_offset:
:  starting chunk index in the file (not a byte offset).

cfa_count:
:  number of chunks the range covers, starting at
   cfa_offset.  When cfa_count is zero, the client MUST
   also supply an empty cfa_chunks array, and the data
   server returns NFS4_OK with an empty cfr_status array.
   A cfa_offset beyond the data server's highest chunk
   with a non-zero cfa_count is not itself an error at the
   operation level: the data server evaluates each
   cfa_chunks entry per its normal per-entry rules and
   returns the co-indexed cfr_status.

cfa_chunks:
:  an array of chunk_owner4 entries
   ({{fig-chunk_owner4}}) naming the specific generations to
   finalize.  For each entry the data server looks up
   the chunk index it associated with the complete
   owner triple when the
   client wrote it via CHUNK_WRITE or
   CHUNK_WRITE_REPAIR.  That recorded chunk index MUST
   lie in [cfa_offset, cfa_offset + cfa_count); if the
   triple does not match any recorded owner association
   on this data server for this file, or the recorded
   chunk index lies outside the requested range, the
   entry is rejected with NFS4ERR_INVAL in the
   corresponding cfr_status slot.  The reserved sentinels
   CHUNK_GUARD_CLIENT_ID_NONE and CHUNK_GUARD_CLIENT_ID_MDS
   MUST NOT appear as the co_client_id of any cfa_chunks
   entry; see {{sec-chunk_guard_none}} and
   {{sec-chunk_guard_mds}}.

The CHUNK_FINALIZE result reports the outcome per chunk in
the same order as cfa_chunks:

cfr_writeverf:
:  a verifier identifying the data server's incarnation
   at the time the finalization completed.  Semantics
   match cwr_writeverf in CHUNK_WRITE: a client that observes a
   different writeverf on a subsequent CHUNK_COMMIT MUST
   re-issue the CHUNK_WRITE before treating any of the
   finalized chunks as durable.

cfr_status:
:  per-chunk finalization status, one entry per
   cfa_chunks entry, co-indexed.  NFS4_OK indicates that
   the named chunk is FINALIZED on return.  Other
   per-entry failure cases:

   *  NFS4ERR_INVAL -- the named generation is not in the
      PENDING state at its recorded chunk index (the
      chunk is EMPTY, FINALIZED at a different generation,
      or COMMITTED), or the triple does not match any
      recorded owner association, or the recorded chunk
      index lies outside [cfa_offset, cfa_offset +
      cfa_count).

   *  NFS4ERR_CHUNK_GUARDED -- the chunk is PENDING but
      the current PENDING owner is a different
      (co_cohort_id, co_client_id) than the one named in
      the cfa_chunks entry.  A client that sees this has
      lost a race with another writer; see
      {{sec-chunk_guard4}}.

   *  NFS4ERR_CHUNK_LOCKED -- the chunk is locked by a
      CHUNK_LOCK held by a different
      stateid; the finalize is rejected.

   The top-level CHUNK_FINALIZE status is NFS4_OK as long
   as the data server could evaluate each cfa_chunks
   entry; per-chunk failures are reported in cfr_status
   rather than by failing the whole operation.  The
   top-level status returns a non-OK code only when the
   request could not be evaluated at all.

CHUNK_FINALIZE persists the stored-generation checksum and
associated metadata (guard, owner, payload identifier, length,
and state) so they survive a data server restart. The request
checksum was checked at CHUNK_WRITE under {{sec-checksum4}};
FINALIZE does not compare the stored checksum with cwa_checksums.  An implementation MAY
defer some metadata persistence to CHUNK_COMMIT instead of
CHUNK_FINALIZE; in that case the FINALIZED state is
recovered by replay of the data server's local journal on
restart.

A chunk that has been FINALIZED but not yet COMMITTED MAY
be rolled back via CHUNK_ROLLBACK,
which returns the chunk to the EMPTY state (or to the
prior COMMITTED generation, if one exists).

A client presents the selected file-info pair's data authorization
stateid in cfa_stateid. Admission for CHUNK_FINALIZE follows the selected coupling
model and private-ownership rules in {{sec-new-ops}}. This explicit field also
supplies authorization when the operation is sent in its own compound.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  every named chunk transitioned from PENDING to
   FINALIZED.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to finalize on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_DELAY:
:  the data server is temporarily unable to process
   the request.

NFS4ERR_FHEXPIRED:
:  the current filehandle has expired.

NFS4ERR_INVAL:
:  arguments named chunks not in PENDING or outside
   the file's mirror set.

NFS4ERR_IO:
:  an I/O error occurred while persisting the
   transition.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_FINALIZE.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

NFS4ERR_STALE:
:  the current filehandle no longer identifies a
   valid file.

## Operation 81: CHUNK_HEADER_READ - Read Chunk Header from File {#sec-CHUNK_HEADER_READ}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_HEADER_READ4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4    chra_stateid;
   ///     offset4     chra_offset;
   ///     count4      chra_count;
   /// };
~~~
{: #fig-CHUNK_HEADER_READ4args title="XDR for CHUNK_HEADER_READ4args" }

### RESULTS

~~~ xdr
   /// /* Upper bound on both chra_count and each of the
   ///  * four co-indexed response arrays.  Bounds argument
   ///  * range width and response-array width together so
   ///  * that a caller cannot request an unbounded scan
   ///  * and a data server cannot construct an unbounded
   ///  * response.
   ///  */
   /// const CHUNK_HEADER_READ_MAX4 = 1024;
   ///
   /// struct retained_predecessor4 {
   ///     chunk_owner4  rp_owner;
   /// };
   ///
   /// enum retained_generation_disposition4 {
   ///     RETAINED_GENERATION_DISPOSITION_ABSENT   = 0,
   ///     RETAINED_GENERATION_DISPOSITION_PRESENT  = 1,
   ///     RETAINED_GENERATION_DISPOSITION_ERRORED  = 2
   /// };
   ///
   /// union optional_retained4
   ///     switch (retained_generation_disposition4
   ///             disposition) {
   /// case RETAINED_GENERATION_DISPOSITION_ABSENT:
   ///     void;
   /// case RETAINED_GENERATION_DISPOSITION_PRESENT:
   ///     retained_predecessor4  restorable;
   /// case RETAINED_GENERATION_DISPOSITION_ERRORED:
   ///     retained_predecessor4  errored;
   /// };
   ///
   /// struct CHUNK_HEADER_READ4resok {
   ///     bool                chrr_eof;
   ///     nfsstat4
   ///         chrr_status<CHUNK_HEADER_READ_MAX4>;
   ///     chunk_state_flags4
   ///         chrr_locked<CHUNK_HEADER_READ_MAX4>;
   ///     chunk_owner4
   ///         chrr_owners<CHUNK_HEADER_READ_MAX4>;
   ///     chunk_guard4
   ///         chrr_guards<CHUNK_HEADER_READ_MAX4>;
   ///     optional_retained4
   ///         chrr_predecessors<CHUNK_HEADER_READ_MAX4>;
   /// };
~~~
{: #fig-CHUNK_HEADER_READ4resok title="XDR for CHUNK_HEADER_READ4resok" }

~~~ xdr
   /// union CHUNK_HEADER_READ4res switch (nfsstat4 chrr_status) {
   ///     case NFS4_OK:
   ///         CHUNK_HEADER_READ4resok     chrr_resok4;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_HEADER_READ4res title="XDR for CHUNK_HEADER_READ4res" }

### DESCRIPTION

CHUNK_HEADER_READ returns the per-chunk metadata
(chunk_owner4, chunk_guard4, lock state, and per-chunk
status) for a range of chunks in the target data file
without returning the chunk payloads.  The operation enables clients and
repair coordinators to inspect chunk lifecycle and
ownership cheaply, without the data-transfer cost of
CHUNK_READ.  CHUNK_HEADER_READ has
no direct analog in {{RFC8881}}; it is the chunk-protocol
counterpart of a stat-like fast probe and exists because
chunks are first-class state-bearing objects whose
ownership, lock state, and lifecycle status are not
recoverable from a byte-offset query.

The client provides:

chra_stateid:
:  the data authorization stateid the metadata server granted for
   this file.  For trusted coupling, admission and
   missing-registration errors follow {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

chra_offset:
:  starting chunk index of the range to inspect (not a
   byte offset).

chra_count:
:  number of chunks the inspection range covers,
   starting at chra_offset.  chra_count MUST NOT
   exceed CHUNK_HEADER_READ_MAX4; a request that
   exceeds the bound is rejected with NFS4ERR_INVAL.
   The bound protects the data server against
   arbitrarily large response construction.

The CHUNK_HEADER_READ result returns five co-indexed
arrays, one entry per chunk in the requested range in
chunk-offset order from chra_offset:

chrr_eof:
:  TRUE if the requested range extended at or past the
   data server's last chunk for this file.  Same
   per-data-server semantics as crr_eof in CHUNK_READ.

chrr_status:
:  per-chunk lifecycle state encoded as an nfsstat4
   (see "Per-Chunk Status Encoding" below).

chrr_locked:
:  per-chunk chunk_state_flags4
   ({{sec-chunk_state_flags4}}).  CHUNK_STATE_FLAGS_LOCKED
   set indicates the chunk currently has a CHUNK_LOCK held
   by some chunk_owner4.  Lock state is reported
   orthogonally to chrr_status so that a locked chunk
   still surfaces its lifecycle state and chunk_owner4 to
   the inspector.

chrr_owners:
:  per-chunk chunk_owner4 ({{fig-chunk_owner4}}).  For a
   chunk whose chrr_status is NFS4_OK the field is the
   COMMITTED generation's owner.  For
   NFS4ERR_PAYLOAD_NOT_ATOMIC the field is the writer of
   the in-progress (PENDING or FINALIZED) generation.
   For NFS4ERR_NOENT (EMPTY chunk) the chunk_owner4 is
   unspecified.

chrr_guards:
:  per-chunk chunk_guard4 ({{fig-chunk_guard4}}) -- the
   (cg_gen_id, cg_client_id) pair the data server holds
   as the chunk's current guard at CHUNK_HEADER_READ
   time.  A caller that intends to update the chunk in
   multiple writer mode uses the corresponding chrr_guards
   entry as the expected prior value for the guard CAS
   ({{sec-multi-writer}}), avoiding the payload cost of
   CHUNK_READ.  For a chunk whose chrr_status is
   NFS4ERR_NOENT (EMPTY) the chunk_guard4 is the
   all-zeros pair (cg_gen_id = 0 and cg_client_id =
   CHUNK_GUARD_CLIENT_ID_NONE, see
   {{sec-chunk_guard_none}}).  chrr_guards is a read-time
   observation; a concurrent writer MAY advance the
   guard between the CHUNK_HEADER_READ response and the
   subsequent CHUNK_WRITE, in which case the CAS returns
   NFS4ERR_CHUNK_GUARDED and the caller re-observes the
   guard per the rollback-and-retry flow in
   {{sec-chunk_guard4}}.

chrr_predecessors:
:  per-chunk immediate-predecessor disposition, one
   optional_retained4 entry per chunk in the returned
   range, co-indexed with chrr_status, chrr_locked, and
   chrr_owners.  Each entry names the read-time state
   of the single most recent retained predecessor of
   the current generation the data server holds for
   that chunk index under the retention scope rule
   ({{sec-system-model-retention-scope}}); the entry's
   discriminant is exactly one of:

   RETAINED_GENERATION_DISPOSITION_ABSENT:

   : the data server holds no retained predecessor at that
     index (either the current chrr_owners generation is the
     only one, or the chunk is EMPTY).  The arm carries no
     owner triple.

   RETAINED_GENERATION_DISPOSITION_PRESENT:

   : the data server retains an immediate predecessor whose
     owner triple is carried in the restorable arm and whose
     payload is in the AVAILABLE read-time state
     ({{sec-system-model-read-time-status}}).  A
     CHUNK_ROLLBACK naming this owner triple satisfies
     "Rollback of COMMITTED Chunks" case (a)
     ({{sec-CHUNK_ROLLBACK}}).

   RETAINED_GENERATION_DISPOSITION_ERRORED:

   : the data server retains the immediate predecessor's
     owner triple (in the errored arm) but its payload is in
     the ERRORED read-time state and cannot be restored by
     CHUNK_ROLLBACK.  A CHUNK_ROLLBACK naming this owner
     triple MUST return NFS4ERR_NO_PREDECESSOR
     ({{sec-NFS4ERR_NO_PREDECESSOR}}); the client falls back
     to best-effort reconstruction via CHUNK_WRITE_REPAIR with an
     authoritative source of its own choosing.
     The owner triple is disclosed so a caller can
     coordinate reconstruction from surviving
     shards.

   The list is informational and MAY change between
   successive CHUNK_HEADER_READ calls -- the data
   server MAY release a predecessor between calls
   under the retention scope rule.  A caller that
   observes a PRESENT disposition and issues
   CHUNK_ROLLBACK before that release remains
   guaranteed by the composed rollback guarantee
   ({{sec-composed-rollback}}) when it holds a
   qualifying lock or escrow; without such a lock,
   the retention scope MAY release the predecessor
   at any time and a subsequent CHUNK_ROLLBACK MAY
   return NFS4ERR_NO_PREDECESSOR even though a
   previous CHUNK_HEADER_READ observed PRESENT.

Cardinality and short responses:

: All five response arrays are the same length; the data
  server MUST NOT sparsify or truncate one array independently
  of the others.

  The response array length N MAY be smaller than chra_count
  when the requested range extends past the data server's last
  chunk (chrr_eof = TRUE, N = the number of chunks the data
  server holds within the requested range) or when the
  fully-populated response would exceed the session-negotiated
  ca_maxresponsesize ({{Section 18.36.3 of RFC8881}}).  In the
  response-size case the data server returns a short response
  with chrr_eof = FALSE containing as many entries N as fit
  under ca_maxresponsesize minus COMPOUND/RPC overhead; the
  client resumes at chra_offset + N.  If even the minimum
  useful response (a single entry) will not fit, the data
  server returns NFS4ERR_REP_TOO_BIG per {{RFC8881}}; the
  client MUST NOT retry with a smaller chra_count and
  instead uses a session or COMPOUND with more available
  response budget.

The operation has several uses:

Whole-file repair scan:
:  A repair actor selected via CB_CHUNK_REPAIR walks the affected chunk
   range and uses the per-chunk chunk_owner4 returned by
   each mirror's data server to identify which chunks
   carry an atomic stripe (all k data shards share the
   same chunk_guard4) and which require reconstruction.
   CHUNK_HEADER_READ is the discovery primitive that
   drives the per-chunk decisions described in
   {{sec-repair-multi-writer}}; without it, a repair
   client would have to issue CHUNK_READ to retrieve the
   full payload of every chunk merely to inspect its
   guard.

Client-side recovery from partial writes:
:  After a network disruption or client restart, a writer
   that holds the file's layout MAY issue
   CHUNK_HEADER_READ to learn which of its prior
   CHUNK_WRITEs reached the data server.  Chunks whose
   chunk_owner4 reports the writer's own (co_cohort_id,
   co_client_id) pair are PENDING or FINALIZED and
   recoverable; chunks absent from the response or
   carrying another writer's owner are not.  The writer
   can then re-issue CHUNK_WRITE for the missing chunks
   or CHUNK_ROLLBACK for the abandoned ones without
   reading payloads it has already committed locally.

Read-side atomicity check:
:  Before issuing a multi-chunk CHUNK_READ in
   multiple-writer mode, a client MAY issue
   CHUNK_HEADER_READ to verify that the chunks in the
   target range share a common `(co_cohort_id,
   co_client_id)` pair in chrr_owners (the cohort-atomicity
   property in
   {{sec-system-model-consistency}}) and MAY additionally
   inspect chrr_guards as a cheaper generation-level
   corroboration.  If the cohort pairs diverge, the
   client knows the read will not be atomic and can
   wait for a writer to commit, retry, or report
   NFS4ERR_PAYLOAD_NOT_ATOMIC via LAYOUTERROR.  This is
   a hint rather than a guarantee: a concurrent writer
   MAY advance a chunk's state between the
   CHUNK_HEADER_READ response and the subsequent
   CHUNK_READ.

Predecessor-guided rollback discovery:

: A caller preparing a CHUNK_ROLLBACK against a COMMITTED
  chunk inspects the corresponding chrr_predecessors entry
  to decide whether CHUNK_ROLLBACK will succeed.

  PRESENT:

  : name the disclosed owner triple in the cra_chunks entry
    of the subsequent CHUNK_ROLLBACK.  "Rollback of
    COMMITTED Chunks" case (a) will succeed subject to the
    composed rollback guarantee's continuous-custody
    condition ({{sec-composed-rollback}}).

  ERRORED:

  : do NOT issue CHUNK_ROLLBACK against the disclosed owner
    triple.  The data server MUST return
    NFS4ERR_NO_PREDECESSOR for that owner; use
    CHUNK_WRITE_REPAIR directly with a reconstructed
    authoritative source.  The disclosed owner triple lets
    the caller coordinate reconstruction from other sources.

  ABSENT:

  : no restorable predecessor exists.  Skip CHUNK_ROLLBACK;
    use CHUNK_WRITE_REPAIR if reconstruction is possible, or
    defer to a guaranteed-pinning mechanism when the caller
    requires the original owner triple be preserved.

  As with the atomicity check, a subsequent lifecycle event
  MAY change a chunk's disposition between the
  CHUNK_HEADER_READ response and the CHUNK_ROLLBACK (a
  PRESENT observation MAY become ABSENT if the retention
  scope releases the predecessor and the caller does not
  hold a qualifying lock or escrow).

Lock probe before write:
:  A client MAY issue CHUNK_HEADER_READ and inspect the
   chrr_locked array to discover whether any chunk in
   the target range is currently held by a CHUNK_LOCK before attempting CHUNK_WRITE,
   avoiding the round-trip cost of receiving
   NFS4ERR_CHUNK_LOCKED.  As above, this is a hint; a
   lock MAY be acquired between the header read and the
   write.

CHUNK_HEADER_READ does not change any chunk state.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

#### Per-Chunk Status Encoding

The per-chunk chrr_status field reports the chunk's
lifecycle state encoded as an nfsstat4:

NFS4_OK:
:  the chunk is COMMITTED and the chunk_owner4 in the
   corresponding chrr_owners slot is the COMMITTED
   generation's owner.

NFS4ERR_PAYLOAD_NOT_ATOMIC:
:  the chunk is PENDING or FINALIZED (a non-globally-visible
   generation is in progress).  The
   chunk_owner4 in the corresponding chrr_owners slot
   names the writer of that in-progress generation.

NFS4ERR_NOENT:
:  the chunk is EMPTY (no COMMITTED generation has been
   written at this offset).  The chunk_owner4 in the
   corresponding chrr_owners slot is unspecified.

NFS4ERR_PAYLOAD_LOST:
:  the chunk is terminally lost or tombstoned and cannot be
   reconstructed.  The corresponding metadata entries identify
   the last retained generation where available; the payload is
   not returned and the client MUST treat the condition as
   terminal rather than retrying repair on another data server.

CHUNK_HEADER_READ never returns NFS4ERR_CHUNK_LOCKED in
chrr_status; lock state is reported orthogonally via
chrr_locked so that locked chunks still surface their
chunk_owner4 to the inspector.

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the chunk headers have been returned.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to read chunk headers on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_DELAY:
:  the data server is temporarily unable to process
   the request.

NFS4ERR_FHEXPIRED:
:  the current filehandle has expired.

NFS4ERR_IO:
:  an I/O error occurred while reading chunk headers.

NFS4ERR_PAYLOAD_LOST:
:  the requested header range is terminally lost or
   tombstoned and no header result can be returned.  For a
   partially affected range, the operation returns NFS4_OK
   with NFS4ERR_PAYLOAD_LOST in the corresponding chrr_status
   entries instead.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_HEADER_READ.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

NFS4ERR_STALE:
:  the current filehandle no longer identifies a
   valid file.

## Operation 82: CHUNK_LOCK - Lock Cached Chunk Data {#sec-CHUNK_LOCK}

### ARGUMENTS

~~~ xdr
   /// const CHUNK_LOCK_FLAGS_ADOPT    = 0x00000001;
   /// const CHUNK_LOCK_FLAGS_TAKEOVER = 0x00000002;
   ///
   /// union chunk_lock_adopt4 switch (bool cla_adopt) {
   ///     case TRUE:
   ///         escrow_id4      cla_escrow_id;
   ///     case FALSE:
   ///         void;
   /// };
   ///
   /// struct CHUNK_LOCK4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4            cla_stateid;
   ///     offset4             cla_offset;
   ///     count4              cla_count;
   ///     uint32_t            cla_flags;
   ///     chunk_owner4        cla_owner;
   ///     chunk_lock_adopt4   cla_adopt;
   /// };
~~~
{: #fig-CHUNK_LOCK4args title="XDR for CHUNK_LOCK4args" }

### RESULTS

~~~ xdr
   /// union CHUNK_LOCK4res switch (nfsstat4 clr_status) {
   ///     case NFS4_OK:
   ///         void;
   ///     case NFS4ERR_CHUNK_LOCKED:
   ///         chunk_owner4    clr_owner;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_LOCK4res title="XDR for CHUNK_LOCK4res" }

### DESCRIPTION

CHUNK_LOCK acquires an exclusive chunk-range lock on the
range specified by cla_offset and cla_count.  While the
lock is held, CHUNK_WRITE, CHUNK_WRITE_REPAIR,
CHUNK_FINALIZE, CHUNK_COMMIT, CHUNK_ROLLBACK, and
CHUNK_UNLOCK operations on any of
the locked chunks from any other chunk_owner4 receive
NFS4ERR_CHUNK_LOCKED in the corresponding per-chunk
status slot.  The lock is associated with the
chunk_owner4 in cla_owner.

CHUNK_LOCK is loosely analogous to LOCK ({{Section 18.10 of RFC8881}})
in that it acquires an exclusive guard against concurrent
modification, but the two operate on different coordinate systems and
use different naming: LOCK is byte range and stateid-based; CHUNK_LOCK
is chunk-range and chunk_owner4-based. CHUNK_LOCK is used in
multiple-writer mode ({{sec-multi-writer}}) to serialize racing
writers on a common chunk range, and in the repair flow
({{sec-repair-selection}}) to transfer lock ownership to a repair
actor via CHUNK_LOCK_FLAGS_ADOPT.

The client provides:

cla_stateid:
:  the data authorization stateid the metadata server granted for
   this file.  For trusted coupling, admission and
   missing-registration errors follow {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

cla_offset:
:  starting chunk index of the lock range (not a byte
   offset).

cla_count:
:  number of chunks the lock range covers, starting at
   cla_offset.

cla_flags:
:  bitmask of CHUNK_LOCK_FLAGS_* values.  Defined:
   CHUNK_LOCK_FLAGS_ADOPT (adopt a metadata-server escrow lock;
   see "Lock Transfer via CHUNK_LOCK_FLAGS_ADOPT" below);
   CHUNK_LOCK_FLAGS_TAKEOVER (transfer ownership of a
   live client-held lock, distinct from adoption; see
   "Live-Client Lock Takeover via
   CHUNK_LOCK_FLAGS_TAKEOVER" below).  The two flags
   are mutually exclusive; a request with both bits set
   MUST be rejected with NFS4ERR_INVAL.  Unknown bits
   MUST be rejected with NFS4ERR_INVAL.

cla_owner:
:  the chunk_owner4 ({{fig-chunk_owner4}}) that will hold
   the lock on success.  The reserved sentinel values
   CHUNK_GUARD_CLIENT_ID_NONE and
   CHUNK_GUARD_CLIENT_ID_MDS MUST NOT appear as the
   co_client_id of cla_owner; see
   {{sec-chunk_guard_none}} and {{sec-chunk_guard_mds}}.
   (A client requesting CHUNK_LOCK_FLAGS_ADOPT MUST use
   its own co_client_id, not the metadata-server escrow sentinel,
   even when adopting from a metadata-server escrow holder.)

cla_adopt:
:  a discriminated union carrying the escrow_id4
   ({{sec-escrow_id4}}) that identifies the specific
   metadata-server escrow lock the caller is adopting.  When
   cla_flags carries CHUNK_LOCK_FLAGS_ADOPT, cla_adopt
   MUST be the TRUE arm and cla_escrow_id MUST match
   the escrow_id4 the metadata server installed on
   this data server for the requested range (identity
   mismatch is one of the state-level causes of
   NFS4ERR_NO_ADOPTABLE_LOCK per
   {{sec-NFS4ERR_NO_ADOPTABLE_LOCK}}).  When cla_flags
   does not carry CHUNK_LOCK_FLAGS_ADOPT, cla_adopt
   MUST be the FALSE arm.  The two conditions
   (bit-flag value and discriminant value) MUST agree;
   a mismatch is rejected with NFS4ERR_INVAL. A TRUE arm containing
   an all-zero cla_escrow_id MUST also fail with NFS4ERR_INVAL;
   unassigned custody must first be named by the metadata server.

The CHUNK_LOCK result returns:

clr_status:
:  NFS4_OK if the lock was acquired (or transferred via
   ADOPT).  NFS4ERR_CHUNK_LOCKED if one or more chunks
   in the range are already locked and the request does
   not carry CHUNK_LOCK_FLAGS_ADOPT.

clr_owner (NFS4ERR_CHUNK_LOCKED case only):
:  the chunk_owner4 of the current lock holder, so the
   caller can identify the blocking writer.

The lock is released by CHUNK_UNLOCK. Under trusted coupling,
expiry or withdrawal preserves it in metadata server escrow under
{{Section 4.4.8 of I-D.haynes-nfsv4-flexfiles-v2}}. Backend-only coupling follows its control protocol. Loose coupling
fences and drains obsolete credentials, retains held locks, and uses
explicit escrow installation and adoption. Every model preserves the
lock-continuity invariant in {{sec-system-model-consistency}}.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

#### Lock Transfer via CHUNK_LOCK_FLAGS_ADOPT

The CHUNK_LOCK_FLAGS_ADOPT flag in cla_flags requests an atomic
transfer of lock ownership to cla_owner for every chunk in
[cla_offset, cla_offset+cla_count).  The data server MUST perform
the transfer as a single atomic step per chunk: there is no window
in which the chunk is unlocked.  After a successful ADOPT, subsequent
CHUNK_WRITE, CHUNK_WRITE_REPAIR, CHUNK_ROLLBACK, and CHUNK_UNLOCK
operations MUST present cla_owner as their chunk_owner4.

The ADOPT and TAKEOVER transitions change lock ownership without
first releasing it. Loose custody transfer uses ADOPT after the
fencing and escrow installation described below.  The lock ordering
invariant -- that every chunk in a payload transitioning through
repair is held by exactly one owner continuously from failure
detection to repair completion -- depends on it.

CHUNK_LOCK_FLAGS_ADOPT is valid only when the metadata server has
selected the caller as repair actor for the range. Under tight
coupling, the data server applies its authenticated actor-designation
mapping. TRUST_STATEID alone carries no repair designation.
Under loose coupling, the client MUST enforce the metadata server's
designation, while the data server checks file access, the exact
escrow identity and range, current issuer incarnation, and lock and
custody state. A client-presented writer tag is not authenticated
proof of designation. All models require the escrow checks below.

Before displacing a failed writer, the metadata server MUST withdraw
its mutation access and establish the selected model's drain barrier.
For loose coupling this is the synthetic-credential barrier in
{{Section 4.2 of I-D.haynes-nfsv4-flexfiles-v2}}. It MUST preserve existing locks and private
state and use CHUNK_ESCROW_INSTALL to establish named custody before
ADOPT. Neither fencing nor a client lease expiry unlocks the chunks.
A new repair context gains private access only through that custody
transfer; ordinary anonymous-stateid requests do not inherit it.

At ADOPT, the covered range MUST be held in the named metadata-server
escrow identified by cla_adopt, under the current authorized issuer
incarnation. Custody can result from trusted retirement, backend
withdrawal, or loose fencing followed by CHUNK_ESCROW_INSTALL. The
prior owner's retained PENDING and FINALIZED generations remain
protected until the repair actor explicitly settles them.

ADOPT MUST NOT displace a live client-held lock. Live-client handoff
uses TAKEOVER where its coupling model permits it. After successful
ADOPT, the repair actor holds the lock and may inspect and settle the
covered private state under the explicit custody authorization.

The data server MUST reject CHUNK_LOCK with
CHUNK_LOCK_FLAGS_ADOPT if cla_owner's co_client_id equals
CHUNK_GUARD_CLIENT_ID_MDS -- that value is reserved for server
production and MUST NOT be presented by a client.  The operation
returns NFS4ERR_INVAL in that case.

#### Live-Client Lock Takeover via CHUNK_LOCK_FLAGS_TAKEOVER

The CHUNK_LOCK_FLAGS_TAKEOVER flag in cla_flags requests
an atomic transfer of lock ownership from a currently
live client-held lock to cla_owner, distinct from
CHUNK_LOCK_FLAGS_ADOPT which transfers from an
metadata-server escrow lock.  The two flags are mutually exclusive:
ADOPT names the metadata server's escrow identity via
cla_adopt, while TAKEOVER names another client's
already-held lock and is used only when the metadata
server has designated cla_owner as the successor to a
displaced live client (for example, when a repair
sequence must proceed while the prior writer's session
remains valid).

Under CHUNK_LOCK_FLAGS_TAKEOVER, cla_adopt MUST be the
FALSE arm (there is no escrow identity being adopted);
the metadata server's designation is what authorizes
the transfer, and the data server verifies the
designation according to the selected coupling model as described
for ADOPT above. Loose clients MUST NOT request TAKEOVER; the data
server MUST reject that flag in a loose access context with
NFS4ERR_NOTSUPP before changing any lock or private state. Loose
custody transfer uses the whole-file fence/drain, unassigned custody,
CHUNK_ESCROW_INSTALL, and ADOPT sequence. TAKEOVER remains available
under trusted or backend-only coupling with its designation checks.  A data server that
receives TAKEOVER from a client not designated as
successor MAY reject with NFS4ERR_ACCESS.  As with
ADOPT, TAKEOVER is atomic: no window exists in which
the chunk is unlocked, and after a successful
TAKEOVER subsequent operations on the range MUST
present cla_owner as their chunk_owner4.

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the requested chunk range has been locked.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to lock chunks on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_CHUNK_LOCKED:
:  one or more chunks in the requested
   range are already locked by another writer.

NFS4ERR_INVAL:
:  the requested range was malformed or outside
   the file's mirror set.

NFS4ERR_NOTSUPP:
:  the data server does not implement CHUNK_LOCK.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

## Operation 83: CHUNK_READ - Read Chunks from File {#sec-CHUNK_READ}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_READ4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4    cra_stateid;
   ///     offset4     cra_offset;
   ///     count4      cra_count;
   /// };
~~~
{: #fig-CHUNK_READ4args title="XDR for CHUNK_READ4args" }

### RESULTS

~~~ xdr
   /// struct read_chunk4 {
   ///     checksum4          cr_checksum;
   ///     uint32_t           cr_effective_len;
   ///     chunk_owner4       cr_owner;
   ///     chunk_guard4       cr_guard;
   ///     uint32_t           cr_payload_id;
   ///     chunk_state_flags4 cr_locked;
   ///     nfsstat4           cr_status;
   ///     opaque             cr_chunk<>;
   /// };
~~~
{: #fig-read_chunk4 title="XDR for read_chunk4" }

~~~ xdr
   /// struct CHUNK_READ4resok {
   ///     bool        crr_eof;
   ///     read_chunk4 crr_chunks<>;
   /// };
~~~
{: #fig-CHUNK_READ4resok title="XDR for CHUNK_READ4resok" }

~~~ xdr
   /// union CHUNK_READ4res switch (nfsstat4 crr_status) {
   ///     case NFS4_OK:
   ///          CHUNK_READ4resok     crr_resok4;
   ///     default:
   ///          void;
   /// };
~~~
{: #fig-CHUNK_READ4res title="XDR for CHUNK_READ4res" }

### DESCRIPTION

The CHUNK_READ operation is based upon the NFSv4.1 READ
operation (see {{Section 18.22 of RFC8881}}) and similarly
reads data from the regular file identified by the current
filehandle, with the difference that CHUNK_READ operates on
the chunk coordinate system used by Flexible File Version 2
layouts rather than on the byte coordinate system.

The client provides a cra_offset of where the CHUNK_READ is
to start and a cra_count of how many chunks are to be read.
cra_offset is the starting chunk index in the file (not a
byte offset); the chunk at index N occupies the bytes
[N * chunk_size, (N + 1) * chunk_size) for encodings with a
uniform chunk size, where chunk_size is taken from
ffv2m_striping_unit_size in the file's layout
({{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}).  For encodings whose parity shards
have variable sizes (the Mojette family), the parity-shard
chunks on a given data server may use a smaller per-shard
chunk size; see {{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-mojette}}.  cra_count is a
count of chunks to read and not bytes to read.

A cra_offset of zero starts reading at the first chunk of
the file.  If cra_offset is greater than or equal to the
number of chunks the data server holds for this file, the
status NFS4_OK is returned with crr_chunks empty and
crr_eof set to TRUE.

If cra_count is zero, CHUNK_READ succeeds and returns zero chunks.
For a positive cra_count, a successful reply MAY return fewer entries
than requested before reaching EOF, including zero entries when no
result is ready. The entries MUST form a contiguous prefix beginning
at cra_offset; the server MUST NOT skip an unreturned position and
append entries for higher chunk indices.

The returned count is the length of crr_chunks, including entries
with per-chunk errors. If the count is less than cra_count and
crr_eof is FALSE, the client MUST continue with a new CHUNK_READ for
the remaining range unless an applicable error, cancellation, or
timeout terminates the read. It advances cra_offset by the returned
count and reduces the remaining cra_count by that count. Per-chunk
errors still follow their specified handling and repair rules.

For a positive remaining count, a zero-length success with
crr_eof = FALSE does not indicate EOF. The client retains the same
offset and remaining count and issues
a new read using bounded backoff and its normal timeout and recovery
limits. It MUST NOT enter an unbounded busy loop. Continuation uses
normal session sequencing for a new request, not replay of the
completed request.

For a positive cra_count before EOF, the server can satisfy a
response-size limit by returning a shorter contiguous prefix. Both
the aggregate cr_chunk bytes and the entire reply must fit the
protocol payload ceiling and available session budget, respectively.
Session accounting includes RPC and COMPOUND overhead. If the first
outstanding otherwise valid entry cannot fit even in a reply
containing only that entry, the data server MUST return
NFS4ERR_REP_TOO_BIG as the top-level operation status, with the void
error arm. It MUST NOT substitute zero-length non-EOF success for
this capacity error.

Reducing cra_count cannot solve a single-entry limit. A session
limit requires a COMPOUND or session with more response budget; an
entry exceeding CHUNK_MAX_PAYLOAD_BYTES requires a different chunk
geometry. A retained older file can still supply entries that fit
both bounds without changing its stored geometry.

The CHUNK_READ result is comprised of an array of
read_chunk4, each describing the metadata and payload of
one chunk.  The array entries are in chunk-index order
starting from cra_offset.  Within each read_chunk4
({{fig-read_chunk4}}):

cr_checksum:
:  the checksum4 ({{sec-checksum4}}) the data server
   computed over the response representation defined in
   {{sec-checksum4}}. The data server first validates the stored
   generation against its persisted checksum, then computes this
   response checksum from the transmitted fields and cr_chunk.  The cs_algorithm field matches
   the layout's ffv2m_checksum_algorithm
   ({{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}); the cs_value carries the
   computed bytes at the length registered for that
   algorithm.  The client uses cr_checksum to detect
   transport corruption between the data server and the
   client; see {{sec-security-checksum-scope}} for the
   scope and limits of checksum protection per algorithm
   class.

cr_effective_len:
:  the byte length of cr_chunk.  This may be smaller than
   the layout's chunk_size when the chunk is the final
   chunk of a file whose size is not chunk-aligned, or
   when the chunk belongs to a variable-size Mojette
   parity shard.

cr_owner:
:  the full owner triple
   of the COMMITTED generation being returned (see
   {{sec-chunk_owner4}}); co_id is the opaque writer-supplied
   per-chunk identifier the client provided at
   CHUNK_WRITE or CHUNK_WRITE_REPAIR time, not a chunk
   index.  A client reading from multiple data servers in
   an erasure-coded layout MUST compare the pair
   `(cr_owner.co_cohort_id, cr_owner.co_client_id)` across
   data servers; agreement of the cohort pair across the k
   data shards is the atomicity invariant on which
   reconstruction depends.  See
   {{sec-system-model-consistency}}.

cr_guard:
:  the (cg_gen_id, cg_client_id) pair the data server holds
   as the chunk's current chunk_guard4 ({{sec-chunk_guard4}})
   at CHUNK_READ time.  A client that intends to update this
   chunk in multiple writer mode uses cr_guard as the
   expected prior value for the guard CAS: it supplies
   cwa_guard.cwg_check = TRUE with cwa_guard.cwg_guard set
   to the observed cr_guard on the subsequent CHUNK_WRITE
   ({{sec-CHUNK_WRITE}}, {{sec-multi-writer}}).  A client
   reading from multiple data servers in an erasure-coded
   layout MAY also compare cr_guard values across shards as
   an auxiliary check on payload atomicity; the cr_owner
   cohort-pair comparison (see the bullet above and
   {{sec-system-model-consistency}}) is the normative
   atomicity invariant and cr_guard adds a cheaper
   generation-level check.  For the
   NFS4ERR_NOENT synthetic zero-filled chunk the cr_guard is
   set to the all-zeros pair (cg_client_id =
   CHUNK_GUARD_CLIENT_ID_NONE, see {{sec-chunk_guard_none}}).

cr_payload_id:
:  the payload-id the writer associated with the chunk at
   CHUNK_WRITE time, used by repair coordinators to
   correlate chunks across mirrors.

cr_locked:
:  chunk_state_flags4 ({{sec-chunk_state_flags4}}).
   CHUNK_STATE_FLAGS_LOCKED set indicates the chunk
   currently has a CHUNK_LOCK held against it.  Lock
   state does not block the read.

cr_status:
:  per-chunk status.  NFS4_OK indicates that cr_chunk is
   the COMMITTED payload.  NFS4ERR_PAYLOAD_NOT_ATOMIC
   indicates the chunk's persisted checksum or guard check
   failed at read time, in which case cr_chunk content
   is undefined; see {{sec-NFS4ERR_PAYLOAD_NOT_ATOMIC}}.
   NFS4ERR_NOENT indicates the chunk is EMPTY (no
   COMMITTED generation has been written at this offset).
   NFS4ERR_PAYLOAD_LOST indicates that the chunk is
   terminally lost or tombstoned; cr_chunk is empty and the
   client MUST surface a terminal error rather than retrying
   repair on another data server.

cr_chunk:
:  the chunk payload bytes. Empty for error statuses other than
   NFS4ERR_NOENT, whose synthetic zero-filled payload is specified
   below.

A chunk that is EMPTY at the requested offset is returned
as a synthetic zero-filled chunk: cr_status is
NFS4ERR_NOENT, cr_chunk is zero-filled to the layout's
chunk_size, cr_owner is set to all-zeros (with co_client_id
= CHUNK_GUARD_CLIENT_ID_NONE, see {{sec-chunk_guard_none}}),
cr_guard is set to the all-zeros pair (cg_gen_id = 0 and
cg_client_id = CHUNK_GUARD_CLIENT_ID_NONE), cr_payload_id is zero,
and cr_effective_len is the byte count of the synthetic payload.
The data server computes cr_checksum over this response header
and the synthetic zero-filled payload under {{sec-checksum4}}.
There is no persisted generation checksum to validate for this hole.

A retained older file can have a nominal chunk size above
CHUNK_MAX_PAYLOAD_BYTES. Its synthetic hole still represents the
entire nominal chunk, so the server MUST NOT shorten that zero-filled
payload, change its reported length, or report EOF to make it fit.
The server MAY first return a fitting prefix before that position.
When the unrepresentable hole is the first outstanding entry, it
MUST return operation-wide NFS4ERR_REP_TOO_BIG with the void error
arm. This response does not classify the stored data as lost or
corrupt and MUST NOT rewrite its bytes or chunk geometry.

The data server MUST set crr_eof to TRUE when the returned prefix
reaches the end of this data server's chunk file, including an empty
reply whose starting offset is already at or beyond EOF. A short
prefix ending before EOF has crr_eof = FALSE, even if the originally
requested range extended past EOF. A zero-length reply before EOF
also has crr_eof = FALSE.  A successful CHUNK_READ of an empty file always
returns crr_eof as TRUE with crr_chunks empty.  Note that
crr_eof reflects the state at the data server only; in a
multi-data-server erasure-coded layout the file's logical
size is reconstructed at the client from the chunk-index
positions at which surviving shards hold non-EMPTY chunks
(observed via successive CHUNK_READs at known offsets),
not from any single data server's crr_eof.  Because co_id
is opaque per {{sec-chunk_owner4}}, the reconstructing
client MUST NOT derive positional information from the
chunk_owner4 values themselves.

A client presents the selected file-info pair's data authorization
stateid in cra_stateid. Admission for CHUNK_READ follows the selected coupling
model and private-ownership rules in {{sec-new-ops}}. This explicit field also
supplies authorization when the operation is sent in its own compound.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

{{fig-example-CHUNK_READ4args}} shows a client requesting
4 chunks starting at chunk index 2.  Data Server 2
responds as in {{fig-example-CHUNK_READ4resok}}: there is
valid data for chunks 2 and 4, a synthetic zero-filled
hole at chunk 3, and no data for chunk 5 (the data server's
last chunk is chunk 4, so crr_eof is TRUE).  The data
server calculates a valid cr_checksum for chunk 3 based on the
response header and synthetic zero-filled payload.

~~~
        Data Server 2
  +--------------------------------+
  | CHUNK_READ4args                |
  +--------------------------------+
  | cra_stateid: 0                 |
  | cra_offset: 2                  |
  | cra_count: 4                   |
  +--------------------------------+
~~~
{: #fig-example-CHUNK_READ4args title="Example: CHUNK_READ4args parameters" }

~~~ art
        Data Server 2
  +--------------------------------+
  | CHUNK_READ4resok               |
  +--------------------------------+
  | crr_eof: true                  |
  | crr_chunks[0]:                 |
  |     cr_checksum: 0x3faddace    |
  |     cr_owner:                  |
  |         co_cohort_id: 0x2a     |
  |         co_client_id: 6        |
  |         co_id: 2               |
  |     cr_payload_id: 1           |
  |     cr_chunk: ....             |
  | crr_chunks[1]:                 |
  |     cr_checksum: 0xdeade4e5    |
  |     cr_owner:                  |
  |         co_cohort_id: 0x0      |
  |         co_client_id: 0        |
  |         co_id: 0               |
  |     cr_payload_id: 0           |
  |     cr_chunk: 0000...00000     |
  | crr_chunks[2]:                 |
  |     cr_checksum: 0x7778abcd    |
  |     cr_owner:                  |
  |         co_cohort_id: 0x2a     |
  |         co_client_id: 6        |
  |         co_id: 4               |
  |     cr_payload_id: 1           |
  |     cr_chunk: ....             |
  +--------------------------------+
~~~
{: #fig-example-CHUNK_READ4resok title="Example: Resulting CHUNK_READ4resok reply" }

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the requested chunks have been returned.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to read this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_DELAY:
:  the data server is temporarily unable to process
   the request.

NFS4ERR_FHEXPIRED:
:  the current filehandle has expired.

NFS4ERR_IO:
:  an I/O error occurred while reading the chunks.

NFS4ERR_NOTSUPP:
:  the data server does not implement CHUNK_READ.

NFS4ERR_REP_TOO_BIG:
:  the first outstanding otherwise valid chunk result cannot fit
   within the protocol reply-payload ceiling or available session
   response budget. This includes an oversized synthetic hole in a
   retained older file. The operation returns no per-chunk results;
   see {{sec-chunk-op-bounds}}.

NFS4ERR_PAYLOAD_NOT_ATOMIC:
:  one or more chunks failed their
   persisted guard or CRC check.  See {{sec-NFS4ERR_PAYLOAD_NOT_ATOMIC}}.

NFS4ERR_PAYLOAD_LOST:
:  one or more requested chunks are terminally lost or
   tombstoned.  The operation returns no payload for those
   entries; the client MUST surface the terminal condition and
   MUST NOT treat it as a transient retry or ordinary I/O error.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

NFS4ERR_STALE:
:  the current filehandle no longer identifies a
   valid file.

## Operation 84: CHUNK_REPAIRED - Confirm Repair of Errored Chunk Data {#sec-CHUNK_REPAIRED}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_REPAIRED4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4        cra_stateid;
   ///     offset4         cra_offset;
   ///     count4          cra_count;
   ///     chunk_owner4    cra_owner;
   /// };
~~~
{: #fig-CHUNK_REPAIRED4args title="XDR for CHUNK_REPAIRED4args" }

### RESULTS

~~~ xdr
   /// union CHUNK_REPAIRED4res switch (nfsstat4 crr_status) {
   ///     case NFS4_OK:
   ///         void;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_REPAIRED4res title="XDR for CHUNK_REPAIRED4res" }

### DESCRIPTION

CHUNK_REPAIRED signals that chunks previously marked as
errored (via CHUNK_ERROR, see {{sec-CHUNK_ERROR}}) have been
repaired and the errored state can be cleared.  The repair
client writes replacement data via CHUNK_WRITE_REPAIR, advances the new chunks
through CHUNK_FINALIZE and
CHUNK_COMMIT, and only then issues
CHUNK_REPAIRED to make the repaired chunks visible to
normal CHUNK_READ traffic again.

CHUNK_REPAIRED has no direct analog in {{RFC8881}}; it is
the chunk-protocol equivalent of clearing a "needs scrub"
flag after a RAID controller has rewritten a parity stripe.
Together with CHUNK_ERROR it forms the data-server-side
state-bit pair that quarantines damaged chunks from
ordinary reads during the repair window.

The client provides:

cra_stateid:
:  the data authorization stateid the metadata server granted to the
   repair actor.  For trusted coupling, admission and
   missing-registration errors follow {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

cra_offset:
:  starting chunk index of the repaired range (not a byte
   offset).

cra_count:
:  number of chunks the repaired range covers, starting
   at cra_offset.  The cra_offset / cra_count range MUST
   match the range named in the original CHUNK_ERROR that
   marked these chunks errored; mismatched ranges are
   rejected with NFS4ERR_INVAL.

cra_owner:
:  the chunk_owner4 ({{fig-chunk_owner4}}) identifying the
   repair actor.  The data server uses this to record
   which actor cleared the errored state.  The reserved
   sentinels CHUNK_GUARD_CLIENT_ID_NONE and
   CHUNK_GUARD_CLIENT_ID_MDS MUST NOT appear in cra_owner;
   see {{sec-chunk_guard_none}} and {{sec-chunk_guard_mds}}.

CHUNK_REPAIRED returns a single top-level status; there is
no per-chunk status array because the data server either
accepts the confirmation for the whole range or returns a
top-level error.

The data server MUST verify before accepting the
confirmation that:

-  every chunk in [cra_offset, cra_offset + cra_count) is
   currently in the errored state, and

-  every chunk in the range has been advanced to COMMITTED
   by a CHUNK_WRITE_REPAIR / CHUNK_FINALIZE / CHUNK_COMMIT
   sequence since the CHUNK_ERROR that marked them errored.

If either precondition fails, the data server returns
NFS4ERR_INVAL and the errored state is left in place.  A
repair actor that sees NFS4ERR_INVAL SHOULD verify the
chunks via CHUNK_HEADER_READ
before retrying.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the repair confirmation has been recorded.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to confirm repair on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_INVAL:
:  the chunks named were not in an errored state,
   or the repair did not match the recorded error.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_REPAIRED.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

## Operation 85: CHUNK_ROLLBACK - Rollback Changes on Cached Chunk Data {#sec-CHUNK_ROLLBACK}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_ROLLBACK4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4        cra_stateid;
   ///     offset4         cra_offset;
   ///     count4          cra_count;
   ///     chunk_owner4    cra_chunks<>;
   /// };
~~~
{: #fig-CHUNK_ROLLBACK4args title="XDR for CHUNK_ROLLBACK4args" }

### RESULTS

~~~ xdr
   /// struct CHUNK_ROLLBACK4resok {
   ///     verifier4       crr_writeverf;
   ///     nfsstat4        crr_chunk_status<>;
   /// };
~~~
{: #fig-CHUNK_ROLLBACK4resok title="XDR for CHUNK_ROLLBACK4resok" }

~~~ xdr
   /// union CHUNK_ROLLBACK4res switch (nfsstat4 crr_status) {
   ///     case NFS4_OK:
   ///         CHUNK_ROLLBACK4resok   crr_resok4;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_ROLLBACK4res title="XDR for CHUNK_ROLLBACK4res" }

### DESCRIPTION

CHUNK_ROLLBACK reverts chunks from the PENDING or
FINALIZED state to their previous state, effectively
undoing a CHUNK_WRITE that has not
yet reached COMMITTED via CHUNK_COMMIT.  The reversion target is the
prior COMMITTED generation, if one exists for the
affected chunk; otherwise the chunk returns to the EMPTY
state ({{fig-chunk-state-machine}}).  CHUNK_ROLLBACK
against a chunk already in the COMMITTED state is
permitted only on the repair path; see "Rollback of
COMMITTED Chunks" below.

CHUNK_ROLLBACK has no direct analog in {{RFC8881}}: NFS
WRITE has no separate finalization or commit step that a
client could undo without contacting other components.
CHUNK_ROLLBACK exists because the chunk state machine
exposes the PENDING and FINALIZED states explicitly, and
the writer needs a way to abandon a non-committed
generation without committing it.

The client provides cra_offset and cra_count to bound the
chunk range, and cra_chunks to name the specific
(chunk_owner4) generations within that range to roll back:

cra_offset:
:  starting chunk index in the file (not a byte offset).

cra_count:
:  number of chunks the range covers, starting at
   cra_offset.

cra_chunks:
:  an array of chunk_owner4 entries
   ({{fig-chunk_owner4}}) naming the specific generations to roll
   back.  For each entry the data server looks up the
   chunk index it associated with the complete
   owner triple when the
   client wrote it via CHUNK_WRITE or
   CHUNK_WRITE_REPAIR.  That recorded chunk index MUST
   lie in [cra_offset, cra_offset + cra_count); if the
   triple does not match any recorded owner association
   on this data server for this file, or the recorded
   chunk index lies outside the requested range, the
   entry is rejected with NFS4ERR_INVAL in the
   corresponding crr_chunk_status slot.  The reserved
   sentinels CHUNK_GUARD_CLIENT_ID_NONE and
   CHUNK_GUARD_CLIENT_ID_MDS MUST NOT appear as the
   co_client_id of any cra_chunks entry; see
   {{sec-chunk_guard_none}} and {{sec-chunk_guard_mds}}.

The CHUNK_ROLLBACK result returns:

crr_writeverf:
:  a verifier identifying the data server's incarnation.
   Semantics match cwr_writeverf in CHUNK_WRITE.

crr_chunk_status:
:  per-chunk rollback status, one entry per cra_chunks
   entry, co-indexed.  NFS4_OK indicates that the named
   generation was reverted (either to a retained
   predecessor COMMITTED or FINALIZED generation, or to
   EMPTY when no predecessor exists).  NFS4ERR_INVAL
   indicates the data server holds a concrete
   invalidation context that identifies the presented
   triple (structurally invalid, or released by an
   explicit CHUNK_ROLLBACK delete case within the
   session slot's replay-cache window), or the recorded
   chunk index lies outside [cra_offset, cra_offset +
   cra_count).  NFS4ERR_NO_PREDECESSOR indicates the
   data server holds no association for the presented
   triple and no concrete invalidation context -- the
   release-scope split is defined normatively at
   {{sec-NFS4ERR_NO_PREDECESSOR}}.  Other per-entry
   failures use the appropriate error code; the
   top-level operation status is NFS4_OK as long as the
   data server could evaluate each entry.

CHUNK_ROLLBACK has two principal scenarios:

1.  A writer in multiple-writer mode that observed
    per-chunk failures in the CHUNK_WRITE response (e.g.,
    NFS4ERR_CHUNK_GUARDED on a subset of chunks) needs to
    abandon the partial write before issuing CHUNK_FINALIZE
    on the chunks that did succeed.  CHUNK_ROLLBACK on the
    abandoned chunks releases their PENDING generation
    cleanly.

2.  A repair actor that wrote reconstructed data via
    CHUNK_WRITE_REPAIR and
    subsequently discovered the reconstruction was wrong
    (for example, a CRC mismatch detected during
    cross-mirror verification) needs to abandon the
    repair before any client commits it.

The data server effects the rollback as follows:

Chunks in PENDING with a matching chunk_owner4:

: the data server deletes the PENDING payload and restores
  the chunk to its prior state (EMPTY, or the prior COMMITTED
  generation if the rollback invariant in
  {{sec-system-model-consistency}} required retention).

Chunks in FINALIZED with a matching chunk_owner4:

: the data server deletes the FINALIZED payload and the
  persisted finalization metadata, restoring the chunk to its
  prior state.

Chunks not in PENDING or FINALIZED at the named generation, or whose chunk_owner4 does not match:

: the corresponding crr_chunk_status slot reports
  NFS4ERR_INVAL or NFS4ERR_NO_PREDECESSOR per the
  release-scope split at {{sec-NFS4ERR_NO_PREDECESSOR}}, and
  the chunk is left unchanged.

#### Deletion Atomicity and Invalidated Triples

CHUNK_ROLLBACK's delete case (successful rollback of a
PENDING or FINALIZED generation, or the abandonment sub-case
of the rollback of COMMITTED chunks below where a displaced
successor is discarded) removes BOTH the payload AND the
recorded owner-to-index association for that generation, in
one atomic step, per the payload/association biconditional
({{sec-system-model-payload-association-biconditional}}).
The generation's owner triple
is then INVALIDATED at that chunk index: it names no
generation the data server holds, and no future CHUNK_WRITE
recreates an association under the same triple.

A subsequent lifecycle operation (CHUNK_COMMIT, CHUNK_FINALIZE, CHUNK_ROLLBACK) that names an
invalidated triple MUST NOT be treated as resurrecting
the deleted generation; the data server MUST NOT attempt
to match the triple against any other record.  The error
returned in the corresponding per-chunk slot depends on
the release scope observable to the caller:

- Within the session slot's replay-cache window of the
  CHUNK_ROLLBACK that performed the delete case (or an
  equivalent slotted retransmission of it), the slot
  reports NFS4ERR_INVAL -- the caller could have observed
  the specific invalidating operation.
- After that replay-cache window has elapsed, or for
  release under any other terminal transition (lease
  expiry, storage-pressure release, retention-scope
  release of an already-invalidated triple), the slot
  reports NFS4ERR_NO_PREDECESSOR -- the data server holds
  no association for the presented triple and cannot
  distinguish it from any other released generation.

Both errors carry the same non-resurrection guarantee
above; they differ only in what the caller can observe
about how the association was released (see
{{sec-NFS4ERR_NO_PREDECESSOR}}).

The invalidation is on the FULL owner triple, not on any
sub-part.  A client that legitimately reuses the same
co_id value under a different co_cohort_id (or against a
different co_client_id) creates a distinct triple and
therefore a distinct generation identity; that new triple
is unaffected by the earlier deletion.  This is what
allows a writer that abandoned a generation via
CHUNK_ROLLBACK to retry with a fresh co_cohort_id -- the
retry is a new generation, not a resurrection of the
deleted one.

The uncertain-replay carve-out
(the CHUNK_ROLLBACK "Idempotence and Uncertain-Replay
Carve-Out" text below) is a narrow exception:
an EXACT reissue of the same CHUNK_ROLLBACK op whose
prior completion was uncertain MAY be treated as
postcondition-equivalent success when the client
independently verifies the deletion postcondition
holds.  This is separate from -- and does NOT resurrect --
the invalidated triple; it merely acknowledges that the
prior op already achieved the deletion the caller
requested.

#### Rollback of COMMITTED Chunks

CHUNK_ROLLBACK against a COMMITTED chunk is permitted
ONLY on the repair path, when a repair actor is
restoring a prior COMMITTED generation that another
client incorrectly advanced.  Two cases separate by
whether the predecessor generation the caller wants to
restore is still present on the data server:

##### Case (a) -- Retained Predecessor

The predecessor generation named in the cra_chunks entry is
still held by the data server (typically the prior COMMITTED
retained under the rollback invariant
({{sec-system-model-retention-scope}}) alongside the displaced
successor, and MUST have survived with its payload+association
pair intact per the biconditional
({{sec-system-model-payload-association-biconditional}})).  The
data server:

- restores the retained predecessor as the current COMMITTED
  generation UNDER ITS ORIGINAL owner triple (the owner triple
  the predecessor was written with) -- its owner-to-index
  association is preserved, so the restored generation MUST
  remain recognizable to subsequent lifecycle operations by
  the same triple; AND
- atomically invalidates the displaced successor's triple via
  the delete case above ("Deletion Atomicity and Invalidated
  Triples") -- the displaced successor's payload+association
  pair is released as one unit; a subsequent lifecycle op
  naming the displaced triple returns NFS4ERR_INVAL within the
  session slot's replay-cache window of this CHUNK_ROLLBACK,
  and NFS4ERR_NO_PREDECESSOR after that window has elapsed,
  per the release-scope split at
  {{sec-NFS4ERR_NO_PREDECESSOR}}.

The restore is atomic with the delete: no intermediate state
exposes both generations as current, and no intermediate state
exposes neither.

##### Case (b) -- Predecessor No Longer Retained

If the predecessor generation named in the cra_chunks entry is
NOT held by the data server -- its payload+association pair
was released some time earlier under the retention scope rule
(lease expiry, an earlier CHUNK_ROLLBACK delete case, or any
other terminal transition) -- the CHUNK_ROLLBACK CANNOT
restore it.  The deleted association is not recreated by any
operation defined in this document.

The corresponding crr_chunk_status slot reports:

NFS4ERR_INVAL:

: when the caller has named a triple released by an explicit
  CHUNK_ROLLBACK delete case within the current session slot's
  replay-cache window.

NFS4ERR_NO_PREDECESSOR:

: in the ordinary case -- release under the retention scope
  rule, or eventual release of an already-invalidated triple
  after the delete case's replay-cache window has elapsed.
  See {{sec-NFS4ERR_NO_PREDECESSOR}} for the choice between
  the two codes.

The caller then consults whatever fallback the deployment
provides.  A repair actor MAY reconstruct authoritative bytes
from surviving shards and issue CHUNK_WRITE_REPAIR to write a
new generation carrying those bytes under a new owner triple.
That new generation is a distinct generation for lifecycle
purposes; it is not the deleted predecessor resurrected.

A client that requires the restored generation to retain the
predecessor's original owner triple, in cases where the
retention scope ({{sec-system-model-retention-scope}}) would
otherwise permit release, MUST use the metadata-server escrow
control plane ({{sec-CHUNK_ESCROW_INSTALL}} through
{{sec-CHUNK_ESCROW_TAKEOVER}}).  Escrow pins the predecessor's
payload and its owner-to-index association jointly against
that release rule for as long as the escrow-lock or a
client-owned lock adopted from it remains in continuous
custody (see {{sec-composed-rollback}}).

A non-repair CHUNK_ROLLBACK against a COMMITTED chunk is
rejected with NFS4ERR_INVAL regardless of case.

#### Stateid and Authorization

A client presents the selected file-info pair's data authorization
stateid in cra_stateid. Admission for CHUNK_ROLLBACK follows the selected coupling
model and private-ownership rules in {{sec-new-ops}}. This explicit field also
supplies authorization when the operation is sent in its own compound.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

#### Idempotence and Uncertain-Replay Carve-Out

CHUNK_ROLLBACK is idempotent on its target: a second
CHUNK_ROLLBACK naming the same generations after the
first has succeeded finds those generations already in
the state the first produced.  Under the ordinary
per-entry rules the second call returns NFS4ERR_INVAL in
each crr_chunk_status slot within the session slot's
replay-cache window of the first call (the first call's
delete case invalidated the triples per "Deletion
Atomicity and Invalidated Triples" above, or the
retained-predecessor restore invalidated the displaced
successor's triple per "Rollback of COMMITTED Chunks"
above); after that window has elapsed the second call
returns NFS4ERR_NO_PREDECESSOR per the release-scope
split at {{sec-NFS4ERR_NO_PREDECESSOR}}.

Uncertain-replay carve-out:

: When the first
CHUNK_ROLLBACK completed at the data server but its
response was lost (network error, dropped connection,
data server restart before the reply was received), the
client cannot distinguish "the op did not run" from
"the op ran and its reply was lost."  A client that
issues an EXACT REISSUE of the same CHUNK_ROLLBACK op
under these conditions MAY treat the resulting
per-chunk NFS4ERR_INVAL (within the replay-cache
window) or NFS4ERR_NO_PREDECESSOR (after the window has
elapsed) as POSTCONDITION-EQUIVALENT SUCCESS on a
slot-by-slot basis, PROVIDED all of the following hold
for that slot:

- the reissue is byte-identical to the original op
  (same cra_offset, same cra_count, same cra_chunks
  array entry) -- a fresh op with an accidentally-matching
  triple does NOT qualify;
- the prior completion is genuinely uncertain (the
  client never observed a per-entry response for that
  slot); AND
- the client INDEPENDENTLY verifies that the target
  postcondition holds.  For the delete case, this
  means observing that the named generation is absent
  at the target chunk index (via CHUNK_HEADER_READ or CHUNK_READ with the retention-scope rules
  understood).  For the retained-predecessor restore
  case, this means observing that the predecessor's
  original triple is now the current COMMITTED
  generation.

The carve-out is narrow by construction: a fresh op
receiving NFS4ERR_INVAL or NFS4ERR_NO_PREDECESSOR never
qualifies, and a reissue that cannot verify the
postcondition also does not qualify -- the client MUST
treat the error as a terminal per-entry failure in
either case.  This prevents the carve-out from being
conflated with the underlying non-resurrection
guarantee, which is unconditional and prohibits the
data server from resurrecting any deleted generation
("Deletion Atomicity and Invalidated Triples" above).
Similar reasoning applies
to exact uncertain reissues of CHUNK_COMMIT and CHUNK_FINALIZE, which are also idempotent on
their targets under the same three predicates.

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the named chunks have been rolled back.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to roll back chunks on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_INVAL:
:  arguments named chunks not eligible for rollback
   or outside the file's mirror set.

NFS4ERR_NO_PREDECESSOR:
:  the named predecessor has no recorded owner-to-index
   association on the data server (retention scope
   released it, or the delete case's replay-cache window
   has elapsed).  See {{sec-NFS4ERR_NO_PREDECESSOR}} for
   the split against NFS4ERR_INVAL.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_ROLLBACK.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

## Operation 86: CHUNK_UNLOCK - Unlock Cached Chunk Data {#sec-CHUNK_UNLOCK}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_UNLOCK4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4        cua_stateid;
   ///     offset4         cua_offset;
   ///     count4          cua_count;
   ///     chunk_owner4    cua_owner;
   /// };
~~~
{: #fig-CHUNK_UNLOCK4args title="XDR for CHUNK_UNLOCK4args" }

### RESULTS

~~~ xdr
   /// union CHUNK_UNLOCK4res switch (nfsstat4 cur_status) {
   ///     case NFS4_OK:
   ///         void;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_UNLOCK4res title="XDR for CHUNK_UNLOCK4res" }

### DESCRIPTION

CHUNK_UNLOCK releases the exclusive chunk-range lock
previously acquired by CHUNK_LOCK.
CHUNK_UNLOCK is loosely analogous to LOCKU ({{Section 18.12 of
RFC8881}}) in that it releases an exclusive guard, but it operates on
chunk-range coordinates and is matched against the chunk_owner4 that
acquired the lock rather than against an open / lock stateid.

The client provides:

cua_stateid:
:  the data authorization stateid the metadata server granted for
   this file.  For trusted coupling, admission and
   missing-registration errors follow {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

cua_offset:
:  starting chunk index of the range to unlock (not a
   byte offset).

cua_count:
:  number of chunks the unlock range covers, starting at
   cua_offset.  The range MUST match exactly the range
   of an outstanding CHUNK_LOCK held by cua_owner;
   partial-range unlock is not supported.

cua_owner:
:  the chunk_owner4 ({{fig-chunk_owner4}}) that holds
   the lock.  The co_client_id MUST match the
   chunk_owner4 that was supplied on the CHUNK_LOCK that
   acquired the lock (including the case of a lock
   transferred via CHUNK_LOCK_FLAGS_ADOPT, in which the
   adopter's chunk_owner4 is the current holder).  The
   reserved sentinel values CHUNK_GUARD_CLIENT_ID_NONE and
   CHUNK_GUARD_CLIENT_ID_MDS MUST NOT appear as the
   co_client_id of cua_owner; see
   {{sec-chunk_guard_none}} and {{sec-chunk_guard_mds}}.
   In particular, a repair actor releasing a lock it
   adopted from the metadata-server escrow owner uses its own
   co_client_id in cua_owner, not
   CHUNK_GUARD_CLIENT_ID_MDS.

The CHUNK_UNLOCK result returns a single top-level
status; there is no per-chunk status array because the
unlock either succeeds for the whole range or returns a
top-level error.

CHUNK_UNLOCK is idempotent in the sense that releasing
chunks that are not currently locked returns NFS4_OK
without effect.  Releasing chunks that are locked by a
different cua_owner returns NFS4ERR_INVAL and leaves the
lock in place.

A client SHOULD issue CHUNK_UNLOCK promptly after
completing the write, write-repair, or commit sequence
that the lock guarded. Under trusted coupling, locks not explicitly
released remain in continuous custody through expiry or withdrawal
under {{Section 4.4.8 of I-D.haynes-nfsv4-flexfiles-v2}}. Backend-only coupling follows
its control protocol. Loose coupling preserves the lock through
credential fencing, drain, and explicit custody transfer. All models
preserve {{sec-system-model-consistency}}. Neither trusted expiry nor
a data-session lease expiry releases a held lock or settles private
state merely because no control request has arrived.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the named chunks have been unlocked, or no lock was
   held (idempotent).

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to unlock chunks on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_INVAL:
:  arguments named chunks not in a locked state
   owned by this caller.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_UNLOCK.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

## Operation 87: CHUNK_WRITE - Write Chunks to File {#sec-CHUNK_WRITE}

### ARGUMENTS

~~~ xdr
   /// union write_chunk_guard4 switch (bool cwg_check) {
   ///     case TRUE:
   ///         chunk_guard4   cwg_guard;
   ///     case FALSE:
   ///         void;
   /// };
~~~
{: #fig-write_chunk_guard4 title="XDR for write_chunk_guard4" }

~~~ xdr
   /// const CHUNK_WRITE_FLAGS_ACTIVATE_IF_EMPTY = 0x00000001;
   ///
   /// struct CHUNK_WRITE4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4           cwa_stateid;
   ///     offset4            cwa_offset;
   ///     stable_how4        cwa_stable;
   ///     chunk_cohort_id4   cwa_cohort_id;
   ///     uint32_t           cwa_client_id;
   ///     uint32_t           cwa_co_ids<>;
   ///     uint32_t           cwa_payload_id;
   ///     uint32_t           cwa_flags;
   ///     write_chunk_guard4 cwa_guard;
   ///     uint32_t           cwa_chunk_size;
   ///     checksum4          cwa_checksums<>;
   ///     opaque             cwa_chunks<>;
   /// };
~~~
{: #fig-CHUNK_WRITE4args title="XDR for CHUNK_WRITE4args" }

### RESULTS

~~~ xdr
   /// struct CHUNK_WRITE4resok {
   ///     count4          cwr_count;
   ///     stable_how4     cwr_committed;
   ///     verifier4       cwr_writeverf;
   ///     nfsstat4        cwr_block_status<>;
   ///     bool            cwr_block_activated<>;
   ///     chunk_owner4    cwr_owners<>;
   /// };
~~~
{: #fig-CHUNK_WRITE4resok title="XDR for CHUNK_WRITE4resok" }

~~~ xdr
   /// union CHUNK_WRITE4res switch (nfsstat4 cwr_status) {
   ///     case NFS4_OK:
   ///         CHUNK_WRITE4resok    cwr_resok4;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_WRITE4res title="XDR for CHUNK_WRITE4res" }

### DESCRIPTION

The CHUNK_WRITE operation is based upon the NFSv4.1 WRITE
operation (see {{Section 18.32 of RFC8881}}) and similarly
writes data to the regular file identified by the current
filehandle, with the difference that CHUNK_WRITE operates
on the chunk coordinate system used by Flexible File
Version 2 layouts rather than on the byte coordinate
system.  Successful chunk writes initially enter the
PENDING state in the chunk state machine
({{fig-chunk-state-machine}}); a subsequent CHUNK_FINALIZE and CHUNK_COMMIT (or the activation shortcut
described below) progress them to COMMITTED.

The client provides a cwa_offset of where the CHUNK_WRITE
is to start and a payload consisting of one or more chunks
packed into the cwa_chunks opaque field.  cwa_offset is
the starting chunk index in the file (not a byte offset);
each chunk occupies cwa_chunk_size bytes within cwa_chunks
except the last, which MAY be shorter when the file size
is not chunk-aligned or when the payload encodes a
variable-size Mojette parity shard
({{Section 3 of I-D.haynes-nfsv4-flexfiles-v2-mojette}}).  The number of chunks in the
payload is ceil(len(cwa_chunks) / cwa_chunk_size). The data server
validates the nominal chunk size under {{sec-chunk-op-bounds}}
before performing this arithmetic, including for an empty payload.

The writer supplies the cohort identity of the payload in
compact form: cwa_cohort_id carries the shared
chunk_cohort_id4 for every chunk in the batch, cwa_client_id
carries the writer's layout-granted identity, and cwa_co_ids
is an array of writer-chosen opaque per-chunk co_id values,
one per chunk in the payload (see {{sec-chunk_owner4}}).
The full cohort triple recorded on the data server for the
chunk at zero-based position i within the payload is
`(cwa_cohort_id, cwa_client_id, cwa_co_ids[i])`.

`cwa_client_id` identifies the writer.  It is
client-presented, metadata-server-assigned: the client presents the
32-bit layout-granted identity that the metadata server
established in ffv2m_client_id (see {{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}) at
layout-grant time; the client MUST NOT substitute any other
value. Under loose coupling, the data server checks synthetic
credentials and file access, and records the originating context
in {{sec-system-model-retention-scope}}. Clients MUST use the
metadata-server-assigned tag; that tag does not independently
authenticate a loose caller.

Under trusted stateid coupling, the data server MUST compare
cwa_client_id against tsa_client_id recorded for the presented
data authorization stateid. Under backend-only coupling, it MUST
compare against the identity that backend protocol bound to the
stateid. A mismatch under either registered model MUST result in
NFS4ERR_BAD_STATEID. In every model, cwa_client_id MUST NOT be
CHUNK_GUARD_CLIENT_ID_NONE or CHUNK_GUARD_CLIENT_ID_MDS; those
sentinels remain reserved for data-server-observed CAS state.
`cwa_cohort_id` is the writer's opaque per-transaction
identifier, shared by every chunk in the payload; the
writer chooses a new `cwa_cohort_id` per distinct write
transaction so that lifecycle operations can distinguish
transactions across all data files (see the discussion of
chunk_cohort_id4 in {{sec-chunk_guard4}}).  The
per-chunk CAS state (chunk_guard4) is carried separately
via cwa_guard.cwg_guard when compare-and-swap is required
({{sec-multi-writer}}).

`cwa_co_ids<>` contains exactly one entry per chunk in the
payload (i.e., `cwa_co_ids_len` MUST equal
`ceil(len(cwa_chunks) / cwa_chunk_size)`); the data server
rejects any other length with NFS4ERR_INVAL.  Within a
single `(cwa_cohort_id, cwa_client_id)`, the `cwa_co_ids`
values in this request MUST be distinct so that lifecycle
operations (CHUNK_FINALIZE, CHUNK_COMMIT, CHUNK_ROLLBACK)
can name individual chunks unambiguously by full triple.  The data
server treats each `cwa_co_ids[i]` as opaque; it does NOT
interpret the value beyond equality comparison, and it MUST
NOT require `cwa_co_ids[i]` to equal `cwa_offset + i` or
any other derived index.  A writer that finds it convenient
to use monotonic per-writer serials or file-index-derived
values MAY do so, but the wire semantics do not privilege
that choice.

cwa_payload_id is a writer-chosen identifier that lets a
repair coordinator correlate chunks of the same logical
write across data servers.

cwa_checksums, when non-empty, MUST contain one checksum
entry per chunk in the payload.  Each entry's cs_algorithm
MUST match ffv2m_checksum_algorithm of the mirror named in
the layout (see {{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}); a mismatch is rejected
with NFS4ERR_INVAL.  The data server validates each chunk's
request checksum using the request representation in
{{sec-checksum4}} and rejects mismatched chunks with NFS4ERR_IO
in the corresponding cwr_block_status slot. After accepting a
chunk, it assigns the stored guard and computes the stored checksum
using the stored representation. It does not persist the supplied
request checksum as the stored checksum.
An empty cwa_checksums array (cwa_checksums_len = 0) indicates that
the client supplied no request checksums. The data server still
computes and persists stored checksums for later verification, but
has no client reference value to check transport corruption on this
write. CHECKSUM_ALG_NONE follows the exception in {{sec-checksum4}}.

cwa_flags carries CHUNK_WRITE_FLAGS_ACTIVATE_IF_EMPTY (see
"Stability and Activation" below).

cwa_guard ({{fig-write_chunk_guard4}}) controls the chunk-guard
CAS check (see "Guarding the Write" below).

A cwa_offset of zero starts writing at the first chunk of
the file.  Unlike READ in {{RFC8881}}, a CHUNK_WRITE whose
cwa_offset extends beyond the current end of the file is
not an error: the data server extends the file's chunk
store to cover the new chunks, with intervening offsets
remaining EMPTY ({{sec-system-model-chunk-state}}) until
they too are written.  If the cwa_chunks payload is empty
(zero bytes), the CHUNK_WRITE succeeds and writes zero
chunks (cwr_count = 0).

For an NFS4_OK operation result, the data server MUST evaluate every
requested chunk and return full co-indexed cwr_block_status,
cwr_block_activated, and cwr_owners arrays. Each array has one entry
per requested chunk, including rejected chunks. The data server MUST
NOT omit a suffix at its discretion. Operation-wide rejections follow
{{sec-chunk-op-bounds}} and the result union's selected error arm.

The CHUNK_WRITE result includes per-chunk outcomes in
cwr_block_status, cwr_block_activated, and cwr_owners, all
co-indexed and one entry per chunk in the payload:

cwr_count:
:  the number of cwr_block_status entries equal to NFS4_OK. Guard,
   checksum, and other per-chunk failures do not contribute to it.
   This count does not identify a successfully written prefix. The
   client uses the per-chunk statuses to determine which positions
   were accepted and which require error handling. A nonempty batch
   whose chunks all fail has cwr_count = 0 and full result arrays.

cwr_committed:
:  the stable_how4 level the data server actually applied
   for accepted chunks.  This MUST be at least as durable
   as cwa_stable; see "Stability and Activation" below.

cwr_writeverf:
:  a verifier identifying the data server's incarnation.
   A client uses cwr_writeverf to detect a data server
   restart that lost UNSTABLE4 writes: if the client's
   subsequent CHUNK_COMMIT returns a different writeverf
   than was returned by an UNSTABLE4 CHUNK_WRITE earlier,
   the chunks may have been lost and the client SHOULD
   re-issue CHUNK_WRITE.  cwr_writeverf changes on every
   data server restart that loses uncommitted state.

cwr_block_status:
:  per-chunk acceptance status; see "Per-Block Acceptance
   Semantics" below.

cwr_block_activated:
:  per-chunk activation flag. For an accepted chunk, TRUE indicates
   that the activation shortcut left it COMMITTED; FALSE indicates
   PENDING, requiring CHUNK_FINALIZE and CHUNK_COMMIT. For a rejected
   chunk, this flag MUST be FALSE and does not establish PENDING
   state or authorize finalization. The corresponding block status
   determines whether the write was accepted.

cwr_owners:
:  per-chunk chunk_owner4 the data server recorded, one
   entry per chunk in the payload (co-indexed with
   cwa_co_ids and cwr_block_status).  Each entry is the
   complete cohort triple `(cwa_cohort_id, cwa_client_id,
   cwa_co_ids[i])` that the data server recorded (or, for
   a rejected slot, the requested triple echoed for
   positional correlation with the failure status in
   `cwr_block_status[i]`).  The data server does NOT
   synthesize per-chunk identity by modifying the writer's
   cohort; the returned triple is the value the client
   supplied, so a client that lost track of its own
   transmitted co_ids array can recover the data server's
   view.  Under the compact carrier the cohort pair
   (cwa_cohort_id, cwa_client_id) is shared across every
   returned entry -- the per-chunk distinction is carried
   entirely by the co_id.

A client presents the selected file-info pair's data authorization
stateid in cwa_stateid. Admission for CHUNK_WRITE follows the selected coupling
model and private-ownership rules in {{sec-new-ops}}. This explicit field also
supplies authorization when the operation is sent in its own compound.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

#### Stability and Activation

The cwa_stable field controls the durability level the
data server guarantees before returning.  The durability
floor for each level covers BOTH the chunk payload AND
its owner-to-index association, so a subsequent
lifecycle operation naming the full owner triple can
locate the recorded chunk index; see
{{sec-system-model-owner-persistence}} for the normative
coupling rule and the "MUST NOT retain payload without
association" invariant.

FILE_SYNC4:
:  The data server MUST commit all written chunks plus
   all chunk-store metadata to stable storage before
   returning.

DATA_SYNC4:
:  The data server MUST commit all written chunk payloads
   to stable storage and enough of the chunk-store
   metadata to retrieve the data before returning.  An
   implementation MAY treat DATA_SYNC4 identically to
   FILE_SYNC4 at a possible performance cost.

UNSTABLE4:
:  The data server is free to commit any portion of the
   chunk payload and metadata to stable storage before
   returning, including all or none.  The data server
   makes only two guarantees: it will not destroy any
   chunk payload it accepted without changing
   cwr_writeverf, and the durability level it ultimately
   applies will not be less than that requested.

The CHUNK_WRITE_FLAGS_ACTIVATE_IF_EMPTY flag in cwa_flags
requests an activation shortcut for first-time writes: a
chunk that was EMPTY before the CHUNK_WRITE and whose
write reaches FILE_SYNC4 or DATA_SYNC4 durability MAY be
transitioned directly to COMMITTED by the data server,
with the corresponding cwr_block_activated entry set to
TRUE in the response.
Without the flag, or for chunks that were not EMPTY
before the write, or for writes at UNSTABLE4 durability,
the chunk enters the PENDING state and reaches COMMITTED
only after a subsequent CHUNK_FINALIZE and CHUNK_COMMIT.

The activation shortcut interacts with concurrent writers
and unstable writes in subtle ways:

-  A chunk written with cwa_stable = UNSTABLE4 cannot be
   activated by CHUNK_WRITE_FLAGS_ACTIVATE_IF_EMPTY
   because the payload has not been committed to stable
   storage; the chunk enters the PENDING state regardless
   of the flag.

-  In the multi-writer mode ({{sec-multi-writer}}) a
   client MUST NOT set CHUNK_WRITE_FLAGS_ACTIVATE_IF_EMPTY
   on any CHUNK_WRITE.  The activation shortcut bypasses
   CHUNK_FINALIZE, so a chunk that reached COMMITTED via
   the shortcut cannot be reverted by the loser's
   CHUNK_ROLLBACK flow described in
   {{sec-chunk_guard4}}; two racing writers whose EMPTY
   activations landed on disjoint subsets of the mirror set
   would leave the stripe permanently non-atomic with no
   protocol path to recovery.  A data server that receives
   a multi-writer-mode CHUNK_WRITE with
   CHUNK_WRITE_FLAGS_ACTIVATE_IF_EMPTY set MUST reject the
   request with NFS4ERR_INVAL in the corresponding
   cwr_block_status slot; the client MUST re-issue without
   the flag, allowing the chunk to enter PENDING and
   proceed through the standard CHUNK_FINALIZE +
   CHUNK_COMMIT path.  The shortcut remains available in
   single writer mode where CAS contention cannot arise.

-  A client that issues an UNSTABLE4 CHUNK_WRITE and
   observes a FALSE entry in cwr_block_activated for a
   chunk MAY still find that chunk COMMITTED on a
   subsequent CHUNK_READ -- another client could have
   activated it via the shortcut after this one's
   response was sent.  cwr_block_activated reflects the
   state at the moment the CHUNK_WRITE result was
   constructed, not a commitment to that state's
   persistence.

#### Guarding the Write

A guarded CHUNK_WRITE is when the writing of a block MUST fail if
cwa_guard.cwg_check is TRUE and the target chunk does not have the
same cg_gen_id as cwa_guard.cwg_guard.cg_gen_id.  This is
useful in read-update-write scenarios.  The client reads a block,
updates it, and is prepared to write it back.  It guards the write
such that if another writer has modified the block, the data server
will reject the modification.

As the chunk_guard4 (see {{fig-chunk_guard4}}) does not have a
chunk_id and the CHUNK_WRITE applies to all blocks in the range of
cwa_offset to the length of cwa_data, then each of the target blocks
MUST have the same cg_gen_id and cg_client_id.  The client SHOULD
present the smallest set of blocks as possible to meet this
requirement.

#### Per-Block Acceptance Semantics

A CHUNK_WRITE targets a contiguous range of blocks on a single
data server.  The data server evaluates each block independently
and reports the outcome per block in cwr_block_status (see
{{fig-CHUNK_WRITE4resok}}):

-  Each block is subjected to the guard check (when
   cwa_guard.cwg_check is TRUE), the cg_client_id validation
   (see {{sec-chunk_guard4}}), and any other local preconditions
   (storage-space limits, tight coupling trust-table state,
   etc.).

-  Blocks that pass their preconditions are written and their
   cwr_block_status entry is NFS4_OK.  Blocks that fail produce
   the appropriate error code
   (NFS4ERR_CHUNK_GUARDED, NFS4ERR_NOSPC, etc.) in the
   corresponding cwr_block_status slot, and their data is
   NOT persisted.

-  cwr_count reflects only the blocks that were written
   successfully; failed blocks do not contribute.

-  The top-level cwr_status is NFS4_OK when the call itself was
   structurally valid and the data server could evaluate each
   block.  Per-block failures are reported in cwr_block_status,
   not by failing the whole operation.  The data server returns
   a top-level error only if it could not evaluate the request
   at all.

This is the "continue and report" discipline.  It is
intentionally not all-or-none: atomicity is already per-chunk
(see {{sec-system-model-consistency}}), so there is no
file-level correctness reason to reject the entire compound
because of a single chunk guard failure. Per-block reporting
identifies accepted and rejected positions. The client follows the
applicable recovery rules for those statuses, including the
transaction-wide guard-loss recovery in {{sec-chunk_guard4}};
cwr_count alone does not identify the recovery range.

The data server does not hold a file-wide lock across the
per-block evaluation.  The chunk_guard4 CAS is evaluated
atomically per chunk at the point the data server updates that
chunk's state, so an interleaving CHUNK_WRITE from a different
client that arrives mid-compound will either win its own CAS
race (and the losing client sees NFS4ERR_CHUNK_GUARDED for the
contested block) or be rejected itself, without introducing
data-server-level locking beyond the per-chunk scope.

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the entire requested batch was evaluated. The per-chunk statuses
   report acceptance or failure, and activation flags distinguish
   accepted PENDING chunks from those already COMMITTED.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to write to this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_CHUNK_GUARDED:
:  the chunk_guard4 condition supplied by
   the client did not match the persisted state.

NFS4ERR_CHUNK_LOCKED:
:  one or more chunks in the requested
   range are locked by another writer.

NFS4ERR_DELAY:
:  the data server is temporarily unable to process
   the request.

NFS4ERR_FHEXPIRED:
:  the current filehandle has expired.

NFS4ERR_IO:
:  an I/O error occurred while persisting the chunks.

NFS4ERR_NOSPC:
:  there is insufficient space at the data server.

NFS4ERR_INVAL:
:  an argument is invalid, including an out-of-range nominal chunk
   size under {{sec-chunk-op-bounds}}. That size failure is an
   operation-wide rejection before mutation.

NFS4ERR_NOTSUPP:
:  the data server does not implement CHUNK_WRITE.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

NFS4ERR_STALE:
:  the current filehandle no longer identifies a
   valid file.

## Operation 88: CHUNK_WRITE_REPAIR - Write Repaired Cached Chunk Data {#sec-CHUNK_WRITE_REPAIR}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_WRITE_REPAIR4args {
   ///     /* CURRENT_FH: file */
   ///     stateid4           cwra_stateid;
   ///     offset4            cwra_offset;
   ///     stable_how4        cwra_stable;
   ///     chunk_cohort_id4   cwra_cohort_id;
   ///     uint32_t           cwra_client_id;
   ///     uint32_t           cwra_co_ids<>;
   ///     uint32_t           cwra_payload_id;
   ///     uint32_t           cwra_chunk_size;
   ///     checksum4          cwra_checksums<>;
   ///     opaque             cwra_chunks<>;
   /// };
~~~
{: #fig-CHUNK_WRITE_REPAIR4args title="XDR for CHUNK_WRITE_REPAIR4args" }

### RESULTS

~~~ xdr
   /// struct CHUNK_WRITE_REPAIR4resok {
   ///     count4          cwrr_count;
   ///     stable_how4     cwrr_committed;
   ///     verifier4       cwrr_writeverf;
   ///     nfsstat4        cwrr_block_status<>;
   ///     chunk_owner4    cwrr_owners<>;
   /// };
~~~
{: #fig-CHUNK_WRITE_REPAIR4resok title="XDR for CHUNK_WRITE_REPAIR4resok" }

~~~ xdr
   /// union CHUNK_WRITE_REPAIR4res switch (nfsstat4 cwrr_status) {
   ///     case NFS4_OK:
   ///         CHUNK_WRITE_REPAIR4resok   cwrr_resok4;
   ///     default:
   ///         void;
   /// };
~~~
{: #fig-CHUNK_WRITE_REPAIR4res title="XDR for CHUNK_WRITE_REPAIR4res" }

### DESCRIPTION

CHUNK_WRITE_REPAIR is the repair-path variant of CHUNK_WRITE.  It writes reconstructed chunk data
to a data server whose chunks have been reported errored
(via CHUNK_ERROR, see {{sec-CHUNK_ERROR}}) or to a
replacement data server selected during whole-file repair.
The data server applies repair-specific policies to the
write that are not appropriate for normal client writes:
the chunk_guard4 CAS check is bypassed (the repair actor
is writing a reconstructed value rather than competing in
a multiple-writer race), and the data server MAY log the
repair separately for operator audit.

CHUNK_WRITE_REPAIR has no direct analog in {{RFC8881}}; it
is the chunk-protocol equivalent of writing reconstructed
data into a RAID stripe whose other members are known
healthy.  The reconstructed data is produced by the repair
client from surviving shards via the erasure-coding
algorithm of the file's layout.

The repair workflow that invokes CHUNK_WRITE_REPAIR is:

1.  The repair actor (selected per
    {{sec-repair-selection}}) reads surviving chunks from
    the remaining data servers via CHUNK_READ.

2.  The repair actor reconstructs the missing chunks
    using the erasure-coding algorithm of the file's
    layout.

3.  The repair actor acquires a CHUNK_LOCK on the target data server to
    prevent concurrent writes during repair.  For repair
    that adopts a metadata-server escrow lock, the CHUNK_LOCK
    carries CHUNK_LOCK_FLAGS_ADOPT
    ({{sec-chunk_guard_mds}}).

4.  The repair actor writes the reconstructed data via
    CHUNK_WRITE_REPAIR.

5.  The repair actor issues CHUNK_FINALIZE and CHUNK_COMMIT to persist the repair.

6.  The repair actor issues CHUNK_REPAIRED to clear the errored state.

7.  The repair actor releases the lock via CHUNK_UNLOCK.

CHUNK_WRITE_REPAIR is also the fallback path used by a
client that received NFS4ERR_NO_PREDECESSOR
({{sec-NFS4ERR_NO_PREDECESSOR}}) from CHUNK_ROLLBACK's
restore case ({{sec-CHUNK_ROLLBACK}} "Rollback of
COMMITTED Chunks", case (b)) -- the named predecessor was
released under the retention scope
({{sec-system-model-retention-scope}}) and CHUNK_ROLLBACK
cannot restore it.  Under this fallback the client
reconstructs authoritative bytes from surviving shards
(or from any other authoritative source it holds) and
writes them via CHUNK_WRITE_REPAIR under a new owner
triple of its own choosing.  The result is a distinct
generation for lifecycle purposes: it carries the
repair actor's own owner triple,
NOT the released predecessor's triple.  The released
predecessor is not resurrected by any operation defined
in this document, including this fallback; a subsequent
lifecycle operation naming the released predecessor's
triple returns NFS4ERR_NO_PREDECESSOR under the release-scope
split at {{sec-NFS4ERR_NO_PREDECESSOR}} -- the
predecessor was released under the retention scope, not
by an explicit CHUNK_ROLLBACK delete case within a live
replay-cache window.  A client that requires the
restored generation to carry the released predecessor's
original triple MUST use a guaranteed-pinning mechanism
as noted in {{sec-NFS4ERR_NO_PREDECESSOR}}, since
CHUNK_WRITE_REPAIR's semantics only produce a new
generation.  When no authoritative source exists for
reconstruction, the fallback itself may terminate at
NFS4ERR_PAYLOAD_LOST ({{sec-NFS4ERR_PAYLOAD_LOST}})
via CB_CHUNK_REPAIR.

The arguments mirror CHUNK_WRITE except that
CHUNK_WRITE_REPAIR has no cwa_flags field (the
activation-shortcut behavior is not offered on the repair
path) and no cwa_guard field (the guard CAS is bypassed
by construction):

cwra_stateid:
:  the data authorization stateid the metadata server granted to the
   repair actor.  For trusted coupling, admission and
   missing-registration errors follow {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

cwra_offset:
:  starting chunk index in the file (not a byte offset).

cwra_stable:
:  the stable_how4 durability level the data server MUST
   apply before returning.  Semantics match cwa_stable in
   CHUNK_WRITE (see {{sec-CHUNK_WRITE}} "Stability and
   Activation").

cwra_cohort_id / cwra_client_id / cwra_co_ids:
:  the compact cohort-identity carrier the repair actor
   uses for the reconstructed payload, mirroring
   CHUNK_WRITE's cwa_cohort_id + cwa_client_id + cwa_co_ids
   per {{sec-CHUNK_WRITE}}.  cwra_cohort_id carries the
   shared chunk_cohort_id4 for every reconstructed chunk
   in the batch; cwra_client_id is the repair actor's
   layout-granted identity; cwra_co_ids is a co-indexed
   array of writer-chosen opaque co_id values, one per
   chunk in cwra_chunks (exactly `ceil(len(cwra_chunks) /
   cwra_chunk_size)` entries; a length mismatch is
   rejected with NFS4ERR_INVAL).  The full cohort triple
   for reconstructed chunk position i is
   `(cwra_cohort_id, cwra_client_id, cwra_co_ids[i])`.
   cwra_client_id MUST be the repair actor's own
   ffv2m_client_id (not CHUNK_GUARD_CLIENT_ID_MDS); the
   cwra_cohort_id is the repair actor's locally chosen
   per-transaction opaque identifier.  The reserved
   sentinels CHUNK_GUARD_CLIENT_ID_NONE and
   CHUNK_GUARD_CLIENT_ID_MDS MUST NOT appear in
   cwra_client_id; see {{sec-chunk_guard_none}} and
   {{sec-chunk_guard_mds}}.  Within a single
   (cwra_cohort_id, cwra_client_id), the cwra_co_ids
   values MUST be distinct so that lifecycle operations
   can name individual reconstructed chunks unambiguously
   by full triple.

cwra_payload_id:
:  the payload-id the repair actor associates with the
   reconstructed payload, used by the repair coordinator
   to correlate this repair across mirrors.

cwra_chunk_size:
:  the nominal chunk size of the reconstructed payload, in bytes.
   It follows the range and pre-mutation validation rules in
   {{sec-chunk-op-bounds}}, even for a short final chunk.

cwra_checksums:
:  per-chunk checksum4 ({{sec-checksum4}}) array.  Semantics
   match cwa_checksums in CHUNK_WRITE: each entry's
   cs_algorithm MUST match ffv2m_checksum_algorithm of the
   mirror named in the layout
   ({{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}), with NFS4ERR_INVAL on mismatch.

cwra_chunks:
:  the reconstructed chunk payload as an opaque blob,
   packed identically to cwa_chunks in CHUNK_WRITE.

The CHUNK_WRITE_REPAIR result reports per-chunk outcomes:

cwrr_count:
:  the number of chunks the data server successfully
   accepted.

cwrr_committed:
:  the stable_how4 level the data server actually applied.
   MUST be at least as durable as cwra_stable.

cwrr_writeverf:
:  a verifier identifying the data server's incarnation.
   Semantics match cwr_writeverf in CHUNK_WRITE.

cwrr_block_status:
:  per-chunk acceptance status, one entry per chunk in
   the payload, co-indexed with cwra_co_ids and
   cwrr_owners.  The top-level CHUNK_WRITE_REPAIR status
   is NFS4_OK as long as the data server could evaluate
   each chunk; per-chunk failures are reported in
   cwrr_block_status rather than by failing the whole
   operation.

cwrr_owners:
:  per-chunk chunk_owner4 the data server recorded, one
   entry per chunk in the payload (co-indexed with
   cwra_co_ids and cwrr_block_status).  Each entry is
   the complete cohort triple
   `(cwra_cohort_id, cwra_client_id, cwra_co_ids[i])`
   that the data server recorded (or, for a rejected
   slot, the requested triple echoed for positional
   correlation with the failure status in
   `cwrr_block_status[i]`).  The data server does NOT
   synthesize per-chunk identity by modifying the
   repair actor's cohort.

The target chunks SHOULD be in the errored state (set by
a prior CHUNK_ERROR) or EMPTY.  If a target chunk is
COMMITTED with valid data, the data server MAY reject the
repair-write with NFS4ERR_INVAL in the corresponding
cwrr_block_status slot to prevent overwriting good data;
the repair actor SHOULD re-verify the chunk before
attempting another repair-write on the same range.

If the current filehandle is not an ordinary file, an
error MUST be returned (NFS4ERR_ISDIR / NFS4ERR_SYMLINK /
NFS4ERR_WRONG_TYPE for non-regular; NFS4ERR_NOTSUPP if
the file is a regular file but not a chunked data file,
per {{sec-ops-client}}).

### RESPONSE CODES

NFS4ERR_TRUST_REQUIRED:
:  Missing registration after authorization-state loss under the
   trusted binding. No array member or data side effect was processed;
   see {{Section 4.4.6 of I-D.haynes-nfsv4-flexfiles-v2}}.

NFS4_OK:
:  the repair-write succeeded.

NFS4ERR_ACCESS:
:  the data authorization stateid or credentials are not
   permitted to write repair data to this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_BAD_STATEID:
:  Invalid, expired, or revoked data authorization, or another
   invalid stateid under the selected control model. Missing
   registration after state loss follows the separate
   NFS4ERR_TRUST_REQUIRED rule above.

NFS4ERR_DELAY:
:  the data server is temporarily unable to process
   the request.

NFS4ERR_FHEXPIRED:
:  the current filehandle has expired.

NFS4ERR_IO:
:  an I/O error occurred while persisting the repair
   data.

NFS4ERR_NOSPC:
:  there is insufficient space at the data server.

NFS4ERR_INVAL:
:  an argument is invalid, including an out-of-range nominal chunk
   size under {{sec-chunk-op-bounds}}. That size failure is an
   operation-wide rejection before mutation.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_WRITE_REPAIR.

NFS4ERR_SERVERFAULT:
:  the data server failed while processing
   the request.

NFS4ERR_STALE:
:  the current filehandle no longer identifies a
   valid file.

## Imported Trusted Stateid Operations {#sec-imported-trust-ops}

{{I-D.haynes-nfsv4-trusted-stateids}} is the sole definition of
operations 89-91, their arguments, results, and response codes.
The enum and dispatch amendments from that document are applied
alongside this document's amendments when assembling NFSv4.2 XDR.

### TRUST_STATEID {#sec-TRUST_STATEID}

Operation 89 registers authorization under
{{Section 4.4 of I-D.haynes-nfsv4-flexfiles-v2}}. It does not assign the layout-control
stateid or authorize a different principal on renewal.

### REVOKE_STATEID {#sec-REVOKE_STATEID}

Operation 90 withdraws one grant. The additional chunk-lock escrow
requirements are defined in {{Section 4.4.8 of I-D.haynes-nfsv4-flexfiles-v2}}.

### BULK_REVOKE_STATEID {#sec-BULK_REVOKE_STATEID}

Operation 91 withdraws the specified issuer/client scope. The same
chunk-lock continuity rules apply to every affected grant.

## Operation 92: CHUNK_ESCROW_INSTALL - Install a metadata-server escrow lock {#sec-CHUNK_ESCROW_INSTALL}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_ESCROW_INSTALL4args {
   ///     /* CURRENT_FH: file */
   ///     uint64_t        ceia_mds_epoch;
   ///     offset4         ceia_offset;
   ///     count4          ceia_count;
   ///     escrow_id4      ceia_escrow_id;
   /// };
~~~
{: #fig-CHUNK_ESCROW_INSTALL4args title="XDR for CHUNK_ESCROW_INSTALL4args" }

### RESULTS

~~~ xdr
   /// union CHUNK_ESCROW_INSTALL4res
   ///     switch (nfsstat4 ceir_status) {
   /// case NFS4_OK:
   ///     escrow_id4      ceir_escrow_id;
   /// default:
   ///     void;
   /// };
~~~
{: #fig-CHUNK_ESCROW_INSTALL4res title="XDR for CHUNK_ESCROW_INSTALL4res" }

### DESCRIPTION

CHUNK_ESCROW_INSTALL is sent by the metadata server
to a data server on the metadata-server-to-data-server control session to
install a metadata-server escrow lock ({{sec-chunk_guard_mds}})
over the chunk range [ceia_offset,
ceia_offset+ceia_count) on the file selected by
CURRENT_FH.  The lock is created with the specified
ceia_escrow_id, which the metadata server will later
present to reference this specific installation on
CHUNK_ESCROW_RELEASE,
in CB_CHUNK_REPAIR, and in
the corresponding CHUNK_LOCK adoption
({{sec-CHUNK_LOCK}}).

ceia_mds_epoch is the metadata server's current
epoch on this data server; the data server rejects
the operation with NFS4ERR_STALE_MDS_EPOCH
({{sec-NFS4ERR_STALE_MDS_EPOCH}}) if the epoch does
not match its recorded value or if the current
epoch's expires_at has passed.

A current-epoch INSTALL can bind its nonzero identity to unassigned
issuer-owned custody created by trusted retirement or
loose synthetic-credential fencing. Naming is atomic
and preserves exclusion, originating ownership, and retained content.
It grants no client access until the existing adoption rules apply.
The metadata server records the new identity and range durably before
issuing the operation, as for any other installation.

An INSTALL MUST NOT overwrite a live-client lock or a different
named escrow. An existing named installation is compatible only when
retrying that same installation. Unassigned custody of another issuer
is also incompatible. These checks include every chunk of a mixed
range before any binding changes.

The install is all-or-nothing across the range: if
any chunk in [ceia_offset, ceia_offset+ceia_count)
carries an incompatible existing lock, the operation
fails with the corresponding per-chunk error at the
operation level (typically NFS4ERR_CHUNK_LOCKED).

On success, ceir_escrow_id echoes ceia_escrow_id
to confirm the identity the data server recorded.
The metadata server MUST retain this identity in
its durable escrow-tuple set before issuing the
call and MUST NOT reuse an escrow_id4 whose
lifecycle is not provably complete
({{sec-escrow_id4}}).

### RESPONSE CODES

NFS4_OK:
:  the metadata-server escrow lock has been installed
   over the requested range with the specified escrow_id4.

NFS4ERR_ACCESS:
:  the metadata server is not authorized to install
   escrows on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_CHUNK_LOCKED:
:  a chunk in [ceia_offset, ceia_offset + ceia_count)
   carries an incompatible existing lock; the install
   is all-or-nothing across the range.

NFS4ERR_INVAL:
:  ceia_offset or ceia_count is malformed, or
   ceia_escrow_id is the reserved all-zeros value.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_ESCROW_INSTALL.

NFS4ERR_PERM:
:  the request arrived on a session whose owning
   clientid has not negotiated EXCHGID4_FLAG_USE_PNFS_CONTROL
   (see {{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}).

NFS4ERR_SERVERFAULT:
:  the data server failed while processing the
   request.

NFS4ERR_STALE_MDS_EPOCH:
:  ceia_mds_epoch does not match the data server's
   recorded value, or the current epoch's
   epoch_expires_at has passed.

## Operation 93: CHUNK_ESCROW_RELEASE - Release a metadata-server escrow lock {#sec-CHUNK_ESCROW_RELEASE}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_ESCROW_RELEASE4args {
   ///     /* CURRENT_FH: file */
   ///     uint64_t        cera_mds_epoch;
   ///     offset4         cera_offset;
   ///     count4          cera_count;
   ///     escrow_id4      cera_escrow_id;
   /// };
~~~
{: #fig-CHUNK_ESCROW_RELEASE4args title="XDR for CHUNK_ESCROW_RELEASE4args" }

### RESULTS

~~~ xdr
   /// union CHUNK_ESCROW_RELEASE4res
   ///     switch (nfsstat4 cerr_status) {
   /// case NFS4_OK:
   ///     void;
   /// default:
   ///     void;
   /// };
~~~
{: #fig-CHUNK_ESCROW_RELEASE4res title="XDR for CHUNK_ESCROW_RELEASE4res" }

### DESCRIPTION

CHUNK_ESCROW_RELEASE is sent by the metadata server
to release a metadata-server escrow lock it previously
installed with CHUNK_ESCROW_INSTALL.  The release is
compare-and-release: the operation succeeds only
when an escrow lock covering the requested range
exists on the data server AND its escrow_id4
matches cera_escrow_id.  If no escrow covers the
range, or the covering escrow's identity differs,
the data server returns NFS4ERR_STALE_ESCROW
({{sec-NFS4ERR_STALE_ESCROW}}) and MUST NOT alter
any current lock or escrow state as a side effect.

The compare-and-release rule ensures that a
metadata server which has been superseded by a
newer incarnation cannot release an escrow the
newer incarnation has since re-installed under a
different identity.

cera_mds_epoch is treated as in
{{sec-CHUNK_ESCROW_INSTALL}}; a stale epoch returns
NFS4ERR_STALE_MDS_EPOCH.

Interaction with adopted locks (see
{{sec-chunk_guard_mds}}): if a repair actor has
already adopted this escrow via CHUNK_LOCK with
CHUNK_LOCK_FLAGS_ADOPT ({{sec-CHUNK_LOCK}}), the
escrow no longer exists on the data server as a
distinct lock (the adoption consumes it and
transfers ownership to the client); a subsequent
CHUNK_ESCROW_RELEASE naming that identity returns
NFS4ERR_STALE_ESCROW and MUST NOT affect the
client-owned adopted lock.  The metadata server
interprets NFS4ERR_STALE_ESCROW after possible
adoption as "the escrow was consumed by ADOPT;
wait for the CB_CHUNK_REPAIR response or a
subsequent revocation-transfer signal before
removing durable escrow-tuple bookkeeping."

### RESPONSE CODES

NFS4_OK:
:  the metadata-server escrow lock matching
   cera_escrow_id has been released.

NFS4ERR_ACCESS:
:  the metadata server is not authorized to release
   escrows on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded.

NFS4ERR_INVAL:
:  cera_offset or cera_count is malformed, or cera_escrow_id is zero.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_ESCROW_RELEASE.

NFS4ERR_PERM:
:  the request arrived on a session whose owning
   clientid has not negotiated EXCHGID4_FLAG_USE_PNFS_CONTROL
   (see {{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}).

NFS4ERR_SERVERFAULT:
:  the data server failed while processing the
   request.

NFS4ERR_STALE_ESCROW:
:  no escrow covers the requested range, or the
   covering escrow's identity differs from
   cera_escrow_id (which may indicate the escrow
   was consumed by CHUNK_LOCK adoption); the data
   server MUST NOT alter any current lock or
   escrow state as a side effect.

NFS4ERR_STALE_MDS_EPOCH:
:  cera_mds_epoch does not match the data server's
   recorded value, or the current epoch's
   epoch_expires_at has passed.

## Operation 94: CHUNK_ESCROW_ENUMERATE - Enumerate metadata-server escrow locks on a file {#sec-CHUNK_ESCROW_ENUMERATE}

### ARGUMENTS

~~~ xdr
   /// /* Upper bound on the ENUMERATE pagination
   ///  * cookie length, applied to both the request
   ///  * ceea_cookie and the response ceer_cookie.
   ///  */
   /// const CHUNK_ESCROW_ENUMERATE_COOKIE_MAX4 = 256;
   ///
   /// struct CHUNK_ESCROW_ENUMERATE4args {
   ///     /* CURRENT_FH: file */
   ///     uint64_t        ceea_mds_epoch;
   ///     offset4         ceea_offset;
   ///     count4          ceea_count;
   ///     uint32_t        ceea_maxcount;
   ///     opaque
   ///         ceea_cookie<CHUNK_ESCROW_ENUMERATE_COOKIE_MAX4>;
   /// };
~~~
{: #fig-CHUNK_ESCROW_ENUMERATE4args title="XDR for CHUNK_ESCROW_ENUMERATE4args" }

### RESULTS

~~~ xdr
   /// /* Upper bound on the number of escrow_enum_entry4
   ///  * values returned in a single ENUMERATE call.
   ///  * Bounds ceer_entries; the caller may still page
   ///  * via ceer_cookie for larger snapshots.
   ///  */
   /// const CHUNK_ESCROW_ENUMERATE_MAX4 = 256;
   ///
   /// struct escrow_enum_entry4 {
   ///     offset4         eee_offset;
   ///     count4          eee_count;
   ///     escrow_id4      eee_escrow_id;
   /// };
   ///
   /// struct CHUNK_ESCROW_ENUMERATE4resok {
   ///     bool                 ceer_eof;
   ///     opaque
   ///         ceer_cookie<CHUNK_ESCROW_ENUMERATE_COOKIE_MAX4>;
   ///     escrow_enum_entry4
   ///         ceer_entries<CHUNK_ESCROW_ENUMERATE_MAX4>;
   /// };
   ///
   /// union CHUNK_ESCROW_ENUMERATE4res
   ///     switch (nfsstat4 ceer_status) {
   /// case NFS4_OK:
   ///     CHUNK_ESCROW_ENUMERATE4resok ceer_resok4;
   /// default:
   ///     void;
   /// };
~~~
{: #fig-CHUNK_ESCROW_ENUMERATE4res title="XDR for CHUNK_ESCROW_ENUMERATE4res" }

### DESCRIPTION

CHUNK_ESCROW_ENUMERATE is sent by the metadata
server to discover which metadata-server escrow locks the
data server currently holds on the file selected
by CURRENT_FH.  Each returned entry names an
installed escrow's range and identity.

ceea_offset and ceea_count bound the inspection
range; ceea_maxcount is the maximum number of
entries the caller is willing to receive
(ceea_maxcount = 0 is legal and is the
op-family capability probe: the data server MUST
return NFS4_OK with an empty ceer_entries array
and ceer_eof = TRUE when it implements the
operation, regardless of any escrows present.
A data server that does not implement the
operation returns NFS4ERR_OP_ILLEGAL at COMPOUND
decode time per {{Section 16.2 of RFC8881}}, which is
distinct from NFS4ERR_NOTSUPP).

Enumeration includes durable unassigned custody, even over EMPTY
chunks beyond data EOF. For such an entry, eee_escrow_id is all zero
and the existing range fields identify held custody, not a releasable
escrow. The metadata server pre-records a fresh nonzero identity and
uses CHUNK_ESCROW_INSTALL to name that range before callback or ADOPT.
The snapshot rules below apply to named and unassigned custody alike.

A metadata server issuing CHUNK_ESCROW_ENUMERATE on a clientid with
EXCHGID4_FLAG_USE_PNFS_CONTROL negotiated asserts support for this
custody inventory, including zero-valued unassigned entries. The
data server MUST include those entries under either coupling model;
EXCHGID4_FLAG_USE_TRUST_STATEID is not required. The metadata server
MUST NOT use a zero-valued inventory entry as a named escrow or
adoption identity. The ceea_maxcount zero capability probe retains
its specified empty result. Control-purpose and issuer checks apply
before either a probe or inventory is processed.

Pagination uses ceea_cookie: on the first call the
caller supplies an empty cookie; the data server
returns a snapshot verifier-plus-cursor in
ceer_cookie that the caller supplies on the next
call to continue enumeration.  The data server
MUST return a verifier-consistent snapshot: no
escrow installed after the first call in a
pagination sequence appears in subsequent calls,
and no escrow released after the first call
disappears from subsequent calls (implementations
may achieve this by snapshotting the escrow set
at first-call time and streaming from the
snapshot).  ceer_eof = TRUE signals the end of
the enumeration.

Non-mutating: the operation observes but does not
modify escrow state.

ceea_mds_epoch is treated as in the sibling
operations; a stale epoch returns
NFS4ERR_STALE_MDS_EPOCH.

### RESPONSE CODES

NFS4_OK:
:  the requested escrow enumeration entries have
   been returned; ceer_eof indicates whether more
   remain.

NFS4ERR_ACCESS:
:  the metadata server is not authorized to
   enumerate escrows on this file.

NFS4ERR_BADXDR:
:  arguments could not be decoded, or ceea_cookie
   is malformed.

NFS4ERR_INVAL:
:  ceea_offset, ceea_count, or ceea_maxcount is
   malformed, or ceea_cookie references a snapshot
   the data server no longer holds.

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_ESCROW_ENUMERATE.  See the
   ceea_maxcount = 0 op-family capability probe in
   the description for the distinction from
   NFS4ERR_OP_ILLEGAL at COMPOUND decode time.

NFS4ERR_PERM:
:  the request arrived on a session whose owning
   clientid has not negotiated EXCHGID4_FLAG_USE_PNFS_CONTROL
   (see {{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}).

NFS4ERR_SERVERFAULT:
:  the data server failed while processing the
   request.

NFS4ERR_STALE_MDS_EPOCH:
:  ceea_mds_epoch does not match the data server's
   recorded value, or the current epoch's
   epoch_expires_at has passed.

## Operation 95: CHUNK_ESCROW_TAKEOVER - Advance metadata-server epoch after incarnation change {#sec-CHUNK_ESCROW_TAKEOVER}

### ARGUMENTS

~~~ xdr
   /// struct CHUNK_ESCROW_TAKEOVER4args {
   ///     /* CURRENT_FH: file (implementation-defined;
   ///      * the operation is per-data-server, not
   ///      * per-file; CURRENT_FH is provided per
   ///      * NFSv4.2 COMPOUND convention). */
   ///     uint64_t             ceta_expected_prior_epoch;
   ///     uint64_t             ceta_new_epoch;
   ///     proof_profile_id4    ceta_proof_profile;
   ///     opaque
   ///         ceta_proof_data<CETA_INCARNATION_PROOF_MAX4>;
   /// };
~~~
{: #fig-CHUNK_ESCROW_TAKEOVER4args title="XDR for CHUNK_ESCROW_TAKEOVER4args" }

### RESULTS

~~~ xdr
   /// union CHUNK_ESCROW_TAKEOVER4res
   ///     switch (nfsstat4 cetar_status) {
   /// case NFS4_OK:
   ///     void;
   /// default:
   ///     void;
   /// };
~~~
{: #fig-CHUNK_ESCROW_TAKEOVER4res title="XDR for CHUNK_ESCROW_TAKEOVER4res" }

### DESCRIPTION

CHUNK_ESCROW_TAKEOVER is the recovery path a
metadata server uses to assume the escrow-control
role on a data server after an incarnation change
(a failover, a restart, or an operator-mediated
recovery).  It carries an incarnation-lease proof
issued by an authority external to the metadata
server (see {{sec-proof-profile}}) which the data
server verifies before advancing its recorded
metadata-server epoch.

The operation is a compare-and-advance:

- ceta_expected_prior_epoch MUST equal the data
  server's currently-recorded metadata-server
  epoch;
- ceta_new_epoch MUST either exceed the prior
  epoch (ordinary takeover / advance) or equal the
  prior epoch when the caller is renewing the
  lease under the same incarnation (renewal
  form; both values equal the data server's
  current epoch, and only the epoch_expires_at
  field is refreshed);
- ceta_proof_profile MUST name a profile the data
  server supports; and
- ceta_proof_data MUST verify under that profile
  per {{sec-proof-profile}}.

All four conditions are evaluated atomically; on
success the data server updates its recorded
epoch and epoch_expires_at values in a single
step, and subsequent CHUNK_ESCROW_INSTALL,
CHUNK_ESCROW_RELEASE, and CHUNK_ESCROW_ENUMERATE
operations from the new epoch are accepted.

For loose chunk-file fencing, successful TAKEOVER also binds the
caller's control clientid, within its authorized issuer scope, to
the accepted epoch and lease. The same-epoch renewal form can
establish or refresh that binding under its existing proof checks.
Each metadata server incarnation MUST use distinct control client
owners and clientids; a previous incarnation's sessions MUST NOT
acquire a new epoch binding merely because their principal matches.
An epoch advance invalidates prior-epoch fencing bindings and MUST
serialize with their in-flight fencing changes. A new control
clientid requires a successful authenticated TAKEOVER or renewal
before it can perform the custody-producing SETATTR fence. This
binding adds no field or operation; it supplies the incarnation
check that SETATTR itself cannot carry. Escrow operations retain
their explicit epoch fields and existing validation rules.
Concurrent takeovers serialize: exactly one
same-expected-prior request wins, and any other
sees NFS4ERR_STALE_MDS_EPOCH on its second
attempt because the prior has advanced.

The strict evaluation order per
{{sec-proof-profile}} is followed:
session-replay-cache lookup first, then
presenter authorization (NFS4ERR_ACCESS on
failure), then profile support (NFS4ERR_NOTSUPP
on unknown profile), then proof verification
(NFS4ERR_ACCESS on failure), then epoch
compare-and-advance (NFS4ERR_STALE_MDS_EPOCH on
mismatch).  This ordering ensures unauthenticated
callers learn nothing about supported profiles
or current epoch state.

Unlike the other CHUNK_ESCROW operations,
CHUNK_ESCROW_TAKEOVER is EXEMPT from the
ongoing epoch_expires_at check applied to
INSTALL, RELEASE, and ENUMERATE: TAKEOVER is
itself the recovery path out of an expired
epoch and carries its own compare-and-advance +
proof-verification semantics.  A metadata server
that has been fenced by a superseding takeover
cannot recover by presenting another
CHUNK_ESCROW_TAKEOVER unless it obtains a valid
fresh incarnation-lease proof from the
authority.

Older escrow state is NOT invalidated by an
epoch advance: escrows installed under the prior
epoch survive; the new incarnation reconciles
them via CHUNK_ESCROW_ENUMERATE and adopts,
releases, or reissues each per its durable
recovery state.  Fencing applies to control
traffic on old epochs, not to the state those
epochs installed.

### RESPONSE CODES

NFS4_OK:
:  the metadata server epoch has been advanced to
   ceta_new_epoch, or refreshed under the renewal
   form.

NFS4ERR_ACCESS:
:  presenter authorization or incarnation-lease
   proof verification failed.  Per
   {{sec-proof-profile}}, this outcome is returned
   both for authorization failure and for proof
   failure so that unauthenticated callers learn
   nothing about supported profiles or current
   epoch state.

NFS4ERR_BADXDR:
:  arguments could not be decoded, or ceta_proof_data
   is structurally malformed.

NFS4ERR_INVAL:
:  ceta_expected_prior_epoch or ceta_new_epoch is
   malformed (for example, ceta_new_epoch precedes
   ceta_expected_prior_epoch and does not equal it
   under the renewal form).

NFS4ERR_NOTSUPP:
:  the data server does not implement
   CHUNK_ESCROW_TAKEOVER, or the presented
   ceta_proof_profile is unknown to the data
   server.

NFS4ERR_PERM:
:  the request arrived on a session whose owning
   clientid has not negotiated EXCHGID4_FLAG_USE_PNFS_CONTROL
   (see {{Section 4.4.2 of I-D.haynes-nfsv4-flexfiles-v2}}).

NFS4ERR_SERVERFAULT:
:  the data server failed while processing the
   request.

NFS4ERR_STALE_MDS_EPOCH:
:  ceta_expected_prior_epoch does not match the
   data server's recorded value; a concurrent
   TAKEOVER has already advanced past it, or the
   caller has been fenced by a superseding
   takeover.

# New NFSv4.2 Callback Operations

~~~ xdr
   ///
   /// /* New callback operations for Erasure Coding start here */
   ///
   ///  OP_CB_CHUNK_REPAIR     = 16,
   ///
~~~
{: #fig-cb-ops-xdr title="Callback Operations XDR" }

The following amendment blocks extend the nfs_cb_argop4 and
nfs_cb_resop4 dispatch unions defined in {{RFC7863}} with arms
for the new callback operation defined in this document.

~~~ xdr
   /// /* nfs_cb_argop4 amendment block */
   ///
   /// case OP_CB_CHUNK_REPAIR: CB_CHUNK_REPAIR4args opcbchunkrepair;
~~~
{: #fig-nfs_cb_argop4-amend title="nfs_cb_argop4 amendment block"}

~~~ xdr
   /// /* nfs_cb_resop4 amendment block */
   ///
   /// case OP_CB_CHUNK_REPAIR: CB_CHUNK_REPAIR4res opcbchunkrepair;
~~~
{: #fig-nfs_cb_resop4-amend title="nfs_cb_resop4 amendment block"}

## Callback Operation 16: CB_CHUNK_REPAIR - Request Repair of Inconsistent Chunk Ranges {#sec-CB_CHUNK_REPAIR}

### ARGUMENTS

~~~ xdr
   /// enum cb_chunk_repair_reason4 {
   ///     CB_REPAIR_REASON_RACE  = 1,
   ///     CB_REPAIR_REASON_SCRUB = 2
   /// };
   ///
   /// struct cb_chunk_range4 {
   ///     offset4         ccr_offset;
   ///     count4          ccr_count;
   ///     nfsstat4        ccr_error;
   /// };
   ///
   /// /* Upper bound on the number of ranges named in a
   ///  * single CB_CHUNK_REPAIR (bounds both ccra_ranges
   ///  * and its co-indexed ccrr_range_status).  A repair
   ///  * batch that exceeds this bound is split across
   ///  * multiple callbacks.
   ///  */
   /// const CB_CHUNK_REPAIR_MAX_RANGES4 = 64;
   ///
   /// struct CB_CHUNK_REPAIR4args {
   ///     nfs_fh4                     ccra_fh;
   ///     stateid4                    ccra_layout_stateid;
   ///     nfstime4                    ccra_deadline;
   ///     cb_chunk_repair_reason4     ccra_reason;
   ///     escrow_id4                  ccra_escrow_id;
   ///     cb_chunk_range4
   ///         ccra_ranges<CB_CHUNK_REPAIR_MAX_RANGES4>;
   /// };
~~~
{: #fig-CB_CHUNK_REPAIR4args title="XDR for CB_CHUNK_REPAIR4args" }

### RESULTS

~~~ xdr
   /// struct CB_CHUNK_REPAIR4res {
   ///     nfsstat4        ccrr_status;
   ///     nfsstat4
   ///         ccrr_range_status<CB_CHUNK_REPAIR_MAX_RANGES4>;
   /// };
~~~
{: #fig-CB_CHUNK_REPAIR4res title="XDR for CB_CHUNK_REPAIR4res" }

### DESCRIPTION

CB_CHUNK_REPAIR is the back-channel by which the metadata
server delivers a repair work item to a repair actor it has
selected per {{sec-repair-selection}}.  The work item names
one or more non-atomic chunk ranges on the file's data
servers for the repair actor to reconstruct or roll back.
The selection rules in {{sec-repair-selection}} are
normative for how a client MUST respond on receipt of this
callback.

CB_CHUNK_REPAIR has no analog in {{RFC8881}}.  {{RFC8881}}
back-channel callbacks operate at the layout layer
(CB_LAYOUTRECALL) or the file-state layer (CB_RECALL,
CB_NOTIFY); CB_CHUNK_REPAIR is the new chunk-layer
callback that drives reconstruction or rollback of
non-atomic chunks without requiring a full layout return.

The metadata server provides:

ccra_fh:
:  the filehandle of the file whose chunks are non-atomic.
   The callback compound carries the filehandle directly;
   there is no preceding PUTFH in callback compounds.

ccra_layout_stateid:
:  the recipient client's current layout stateid for the
   file if one is held.  A client that does not hold a
   layout on ccra_fh MUST ignore ccra_layout_stateid (it
   will be the anonymous stateid in that case) and MUST
   acquire one via LAYOUTGET before issuing any CHUNK
   operation on the ranges.

ccra_deadline:
:  an absolute nfstime4 (seconds and nanoseconds since
   the epoch, as defined in {{Section 3.3.1 of RFC8881}})
   by which the client is expected to have driven every
   range to completion (CHUNK_REPAIRED on the
   reconstruction path, or CHUNK_UNLOCK on the rollback
   path).  As with `tsa_expire`
   ({{Section 4.4.7 of I-D.haynes-nfsv4-flexfiles-v2}}), the wall-clock
   representation assumes the metadata server and the
   repair actor maintain clock synchronization within one
   metadata-server lease period (see the clock-sync
   paragraph in {{Section 4.4.7 of I-D.haynes-nfsv4-flexfiles-v2}} for the
   deployment options when this cannot be guaranteed);
   under skew, missing the deadline is not
   safety-critical because state cannot be corrupted, but
   spurious deadline expiry SHOULD be avoided by setting
   `ccra_deadline` to at least (current-wall-clock +
   deadline-budget + expected-skew).
   Missing the deadline does not corrupt state -- the
   metadata server MAY re-select another repair actor
   after the deadline elapses -- but a client that has
   missed the deadline MUST re-verify its layout and the
   chunk lock state before continuing any repair-related
   CHUNK operation.

ccra_reason:
:  distinguishes the two flows that cause the metadata
   server to issue a repair callback:

   CB_REPAIR_REASON_RACE:
   :  A live-race repair.  A client (not necessarily the
      recipient of this callback) detected a chunk-level
      non-atomicity at write or read time and reported it
      via LAYOUTERROR.  The metadata server is driving
      repair synchronously because the affected chunk is
      on the critical path of some I/O.  The recipient
      SHOULD prioritize the callback over background
      work.

   CB_REPAIR_REASON_SCRUB:
   :  A background scrub.  The metadata server has
      detected stale or non-atomic payloads during a
      scheduled integrity sweep and is opportunistically
      driving repair.  No client is currently blocked on
      these ranges.  The recipient MAY schedule the
      callback at lower priority than
      CB_REPAIR_REASON_RACE, and MAY return NFS4ERR_DELAY
      to defer repair to a more convenient time; the
      metadata server will retry.

   The two reasons share all other semantics: the same
   ccra_ranges encoding, the same response codes, the same
   deadline contract.  Only the priority and retry
   behavior differs.

ccra_escrow_id:
:  the escrow_id4 ({{sec-escrow_id4}}) of the metadata-server escrow
   lock the metadata server installed to cover every
   range in this callback.  The client presents this
   same escrow_id4 in the cla_adopt discriminant of the
   CHUNK_LOCK request that adopts the escrow (see
   {{sec-CHUNK_LOCK}} "Lock Transfer via
   CHUNK_LOCK_FLAGS_ADOPT"); the data server matches on
   full identity, so a callback ranges over a single
   escrow identity.  If the repair spans ranges the
   metadata server installed under distinct escrow
   identities (for example, when a multi-data-server
   repair needs its own escrow per data server), the
   metadata server MUST issue one CB_CHUNK_REPAIR per
   escrow identity rather than mixing them into a
   single callback.

ccra_ranges:
:  the list of every chunk range the metadata server
   requests the client to repair.  Each entry carries its
   own ccr_error describing the failure mode the client
   is being asked to remedy.  The repair strategy depends
   on the error code; see {{sec-repair-selection}} for
   the normative and guidance split.  The array is
   bounded by CB_CHUNK_REPAIR_MAX_RANGES4; if a repair
   set exceeds that bound, the metadata server splits
   it across multiple callbacks.

The metadata server SHOULD keep each CB_CHUNK_REPAIR
compound within the back-channel maximum
(ca_maxrequestsize) negotiated in CREATE_SESSION (see
{{Section 18.36.3 of RFC8881}}).  If the set of affected
ranges would exceed that maximum, the metadata server MAY
issue multiple CB_CHUNK_REPAIR callbacks to the same
client.  Each callback is independent; the client drives
each to completion before the deadline on that callback's
ranges.

The metadata server MUST NOT name a range in ccra_ranges
unless the data server holds a chunk lock on that range at
the time the callback is issued (the failure occurred in
or around a PENDING or FINALIZED state that established
the lock).  The repair actor MUST use CHUNK_LOCK with
CHUNK_LOCK_FLAGS_ADOPT ({{sec-CHUNK_LOCK}}) to take
ownership of the lock before issuing CHUNK_WRITE_REPAIR,
CHUNK_ROLLBACK, or CHUNK_WRITE on any chunk in a requested
range.  Because callback delivery and lock state can race,
a repair actor that receives NFS4ERR_NO_ADOPTABLE_LOCK on
the adoption MUST report the mismatch via
ccrr_range_status per
{{sec-NFS4ERR_NO_ADOPTABLE_LOCK}} rather than attempt
recovery.

CB_CHUNK_REPAIR returns a top-level ccrr_status plus a
co-indexed per-range status array ccrr_range_status.

When the entire callback fails at once -- decode failure,
authorization failure, session-stale, and other conditions
that fail every range -- the operation-wide error is placed
in ccrr_status and ccrr_range_status MUST be empty (zero
entries).

When the callback is well-formed and evaluated per range,
ccrr_range_status carries exactly one nfsstat4 per entry in
ccra_ranges, co-indexed, and ccrr_status is one of:

NFS4_OK:

: every range reached CHUNK_REPAIRED or CHUNK_UNLOCK per
  the completion contract; every ccrr_range_status entry is
  NFS4_OK.

NFS4ERR_PARTIAL ({{sec-NFS4ERR_PARTIAL}}):

: at least one range did not reach the completion state.
  The metadata server MUST consume the ccrr_range_status
  array to determine per-range outcome; the array is
  authoritative.  An NFS4ERR_PARTIAL response with an empty
  array is malformed and MUST be rejected.

A non-empty ccrr_range_status pairs only with NFS4_OK or
NFS4ERR_PARTIAL at the top level; every other top-level
nfsstat4 carries an empty ccrr_range_status.

See "RESPONSE CODES" below for the normative
meanings the metadata server attaches to each
returned top-level nfsstat4.

### RESPONSE CODES

The ccrr_status value returned by the client has the following
normative meanings to the metadata server:

NFS4_OK:
:  The client has accepted the request and driven every range in
this callback to completion (CHUNK_REPAIRED or CHUNK_UNLOCK on
every affected chunk).  The metadata server clears the repair
queue entry.

NFS4ERR_DELAY:
:  The client has accepted the request but requires more time.
The metadata server MAY extend the deadline by issuing a new
CB_CHUNK_REPAIR with a later ccra_deadline, or MAY re-select
another client.  The client continues to hold any locks it has
adopted until the original or extended deadline.

NFS4ERR_ENCODING_NOT_SUPPORTED:
:  The client does not implement the encoding type of the layout
and cannot reconstruct.  The metadata server MUST NOT retry with
the same client and SHOULD select a different client.

NFS4ERR_PAYLOAD_LOST:
:  The client has concluded that the identified ranges cannot
be repaired -- there are not enough surviving shards to
reconstruct and rollback is also impossible.  The metadata
server MUST NOT retry the repair and transitions the affected
ranges into an implementation-defined damaged state.  See
{{sec-NFS4ERR_PAYLOAD_LOST}}.

NFS4ERR_PARTIAL:
:  At least one range in the callback did not reach the
completion contract.  The metadata server MUST consume the
co-indexed ccrr_range_status array to determine the per-range
outcome; NFS4ERR_PARTIAL is not a whole-callback retriable
error and MUST NOT be treated as one.  The array is
authoritative: each ccrr_range_status entry maps directly to
the co-indexed entry in ccra_ranges and is evaluated on its
own terms (NFS4_OK, NFS4ERR_DELAY, NFS4ERR_ENCODING_NOT_SUPPORTED,
NFS4ERR_PAYLOAD_LOST, or another per-range disposition) per
the result contract above.  An NFS4ERR_PARTIAL response with an
empty ccrr_range_status array is malformed and the metadata
server MUST reject the callback response.  See
{{sec-NFS4ERR_PARTIAL}}.

All other error codes listed in {{tbl-cb-ops-and-errors}} are
treated by the metadata server as retriable: the metadata server
MAY issue a subsequent CB_CHUNK_REPAIR to the same or a
different client.  If the client becomes unreachable (no
response within the deadline), the metadata server re-selects
per {{sec-repair-selection}}.

#  Composed Rollback Guarantee and Error Decision Tree {#sec-composed-rollback}

The flexible file v2 layout chunk protocol combines three
related mechanisms -- writer-supplied opaque owner identity
({{sec-chunk_owner4}}), best-effort predecessor
discovery ({{sec-CHUNK_HEADER_READ}} /
{{sec-NFS4ERR_NO_PREDECESSOR}}), and metadata-server escrow
control-plane pinning ({{sec-CHUNK_ESCROW_INSTALL}} /
{{sec-CHUNK_ESCROW_RELEASE}} /
{{sec-CHUNK_ESCROW_ENUMERATE}} /
{{sec-CHUNK_ESCROW_TAKEOVER}},
{{sec-chunk_guard_mds}}) -- that together deliver a
CONDITIONAL rollback guarantee.  This section states the
guarantee scope precisely and specifies the client-side
decision tree over the composed error set.

##  Guarantee Scope {#sec-composed-rollback-scope}

The composed guarantee is against protocol-level
garbage collection and owner-association release only,
NOT against storage or integrity failures.  It applies
only when three conditions all hold at the moment a
CHUNK_ROLLBACK is issued
against the named predecessor:

1. Present at acquisition.  The predecessor
   generation must have existed on the data server at
   the time the qualifying CHUNK_LOCK or metadata-server escrow
   was acquired.  Predecessors that had already been
   released under the retention scope
   ({{sec-system-model-retention-scope}}) before any
   qualifying lock or escrow was acquired are not
   covered.
2. Continuous custody.  The lock or escrow
   custody chain must have remained uninterrupted
   through the rollback decision window.  Custody
   handoffs are permitted (a client-owned lock
   adopted from a metadata-server escrow lock preserves the
   escrow_id4 per {{sec-chunk_guard_mds}}, and a
   subsequent revocation-transfer re-emits the same
   escrow_id4 to a new metadata-server escrow lock, keeping the
   custody chain continuous), but any interval in
   which the predecessor was covered by neither a
   qualifying lock nor a metadata-server escrow lock breaks
   continuity.
3. Payload remains AVAILABLE.  The predecessor's
   payload MUST be in the AVAILABLE read-time state
   ({{sec-system-model-read-time-status}}).  A
   predecessor whose payload has become ERRORED
   through media loss, unrecoverable corruption,
   loss of all redundant data servers, or non-conforming
   data-server behavior is not covered
   -- an ERRORED predecessor follows the best-effort
   reconstruction path
   ({{sec-CHUNK_WRITE_REPAIR}}) and MAY terminate
   at NFS4ERR_PAYLOAD_LOST via CB_CHUNK_REPAIR.

When all three conditions hold, a CHUNK_ROLLBACK
that names the predecessor's original owner triple
is guaranteed to restore the predecessor as the
current COMMITTED generation with its original
triple intact
({{sec-CHUNK_ROLLBACK}} "Rollback of COMMITTED
Chunks", case (a)).  When any condition fails, the
call may return NFS4ERR_NO_PREDECESSOR
({{sec-NFS4ERR_NO_PREDECESSOR}}) or NFS4ERR_INVAL
and the caller falls back to best-effort
reconstruction as described in
{{sec-CHUNK_WRITE_REPAIR}} -- best-effort
reconstruction into a NEW generation under a NEW
owner triple, or terminal NFS4ERR_PAYLOAD_LOST
when no authoritative source exists.

The guarantee is a protocol-level protection against
premature release: flexible file v2 layout implementations
MUST NOT release the payload or owner-to-index association of
a predecessor covered by an active qualifying lock or
metadata-server escrow lock, per the payload/association
biconditional
({{sec-system-model-payload-association-biconditional}})
and the retention scope
({{sec-system-model-retention-scope}}) as extended
by the escrow-pin mechanism.  It is not a
guarantee against exogenous failures of the
storage substrate.

##  Client-Side Error Decision Tree {#sec-composed-rollback-tree}

A client operating over the composed error set
distinguishes control-plane failures (which the
metadata server must resolve) from data-plane
failures (which the client can address via
fallback).  Ordering matters: control-plane
failures must be resolved before data-plane
recovery is attempted.

CHUNK_LOCK with CHUNK_LOCK_FLAGS_ADOPT -> NFS4ERR_NO_ADOPTABLE_LOCK ({{sec-NFS4ERR_NO_ADOPTABLE_LOCK}}):

: custody / control-plane failure BEFORE any usable lock is
  in hand.  The four state causes (no escrow / identity
  mismatch / reconciliation hold / already-adopted) are all
  conditions the metadata server is best placed to resolve.
  The client MUST report the outcome via the
  ccrr_range_status array ({{sec-CB_CHUNK_REPAIR}}) and MUST
  NOT unilaterally retry the adoption or begin the
  CHUNK_WRITE_REPAIR fallback path
  ({{sec-CHUNK_WRITE_REPAIR}}); that fallback assumes a
  usable lock, and no lock exists here to fall back under.

CHUNK_LOCK -> NFS4ERR_ACCESS:

: presenter authorization failure.  Report to the metadata
  server; do not retry.

After successful CHUNK_LOCK / ADOPT -> CHUNK_HEADER_READ:

: read the primary owner and chrr_predecessors array.  If the
  intended predecessor's triple appears in the list, proceed
  to CHUNK_ROLLBACK.  If absent, the CHUNK_WRITE_REPAIR
  fallback path may begin directly (do not issue
  CHUNK_ROLLBACK against a predecessor known-absent).

CHUNK_ROLLBACK -> NFS4ERR_NO_PREDECESSOR ({{sec-NFS4ERR_NO_PREDECESSOR}}):

: data-plane result AFTER a usable lock is in hand.  The
  actor has the lock; there is simply no restorable
  predecessor.  The client MAY invoke best-effort
  reconstruction via CHUNK_WRITE_REPAIR under a new owner
  triple ({{sec-CHUNK_WRITE_REPAIR}}); fallback MAY terminate
  at NFS4ERR_PAYLOAD_LOST ({{sec-NFS4ERR_PAYLOAD_LOST}}) if
  no authoritative source exists.

CHUNK_ROLLBACK -> NFS4ERR_INVAL or NFS4ERR_NO_PREDECESSOR for a fresh op naming a released triple:

: terminal per-entry failure.  Caller holds a stale
  reference; no operation defined in this document
  resurrects the deleted generation.  The data server
  returns NFS4ERR_INVAL within the delete case's
  session-slot replay-cache window and NFS4ERR_NO_PREDECESSOR
  after the window has elapsed or for any other terminal
  release (per the release-scope split at
  {{sec-NFS4ERR_NO_PREDECESSOR}}).  Compare either code to
  the uncertain-replay carve-out ({{sec-CHUNK_ROLLBACK}}
  "Idempotence and Uncertain-Replay Carve-Out") which
  permits an EXACT reissue after uncertain prior completion
  to treat NFS4ERR_INVAL or NFS4ERR_NO_PREDECESSOR as
  postcondition-equivalent success, but ONLY when the caller
  independently verifies the postcondition holds.

Any CHUNK_ESCROW operation -> NFS4ERR_STALE_ESCROW ({{sec-NFS4ERR_STALE_ESCROW}}):

: control-plane identity mismatch or no covering escrow on
  the metadata server's own CHUNK_ESCROW_RELEASE.  The
  response never authorizes tuple removal by itself when
  adoption may have consumed the escrow (see
  {{sec-CHUNK_ESCROW_RELEASE}}).

Any CHUNK_ESCROW operation -> NFS4ERR_STALE_MDS_EPOCH ({{sec-NFS4ERR_STALE_MDS_EPOCH}}):

: the metadata server has been fenced by a superseding
  CHUNK_ESCROW_TAKEOVER.  The metadata server MUST obtain a
  fresh incarnation-lease token and reissue via
  CHUNK_ESCROW_TAKEOVER;
  TAKEOVER is exempt from this rejection.

CB_CHUNK_REPAIR response -> NFS4ERR_PARTIAL ({{sec-NFS4ERR_PARTIAL}}):

: at least one named range did not reach completion; the
  metadata server MUST consume the per-range
  ccrr_range_status array ({{sec-CB_CHUNK_REPAIR}}) to
  determine per-range outcome.

The essential distinction is that
NFS4ERR_NO_ADOPTABLE_LOCK and
NFS4ERR_NO_PREDECESSOR both prevent the direct
rollback path, but at different lifecycle stages
and with different recovery authorities:
NFS4ERR_NO_ADOPTABLE_LOCK is a custody / control-plane
failure BEFORE the actor obtains usable
custody (unrecoverable unilaterally), while
NFS4ERR_NO_PREDECESSOR is a data-plane result
AFTER successful adoption where the actor
already holds the lock but finds no restorable
predecessor data (the actor MAY invoke
best-effort reconstruction via
CHUNK_WRITE_REPAIR).  A client that receives one MUST NOT
treat it as the other.

##  Worked Example: Composed Rollback and Fallback {#sec-composed-rollback-trace}

The following worked example exercises the three
composed conditions.  A single file has chunk index
5 previously written by client 7 with co_cohort_id
41 and co_id 100 (owner triple (41, 7, 100)) and then
overwritten by client 7 with co_cohort_id 42 and co_id
101 (owner triple (42, 7, 101)), which reached the
COMMITTED state.  The metadata server determines
that the (42, 7, 101) commit was incorrect and
initiates rollback.  The trace shows the happy
path, the lost-callback branch, and the fallback
contrast.

Note that the owner triple is (co_cohort_id,
co_client_id, co_id) throughout, per
{{sec-chunk_owner4}}; per-chunk CAS state
(cg_gen_id, cg_client_id) is data-server-managed and is
distinct from these owner-identity numbers.

### Happy Path (all three conditions hold) {#sec-composed-rollback-happy}

1. The metadata server proactively installs an
   metadata-server escrow lock over chunk index 5 by sending
   CHUNK_ESCROW_INSTALL with escrow_id4 E1 while
   the (41, 7, 100) predecessor is still
   AVAILABLE on the data server.  The data server
   accepts and echoes E1 in ceir_escrow_id.  Per
   {{sec-composed-rollback-scope}} conditions 1
   and 3, the predecessor is now under continuous
   metadata-server escrow custody and remains AVAILABLE.

2. The metadata server sends CB_CHUNK_REPAIR to a
   selected repair actor with ccra_escrow_id =
   E1 and a range naming chunk index 5.

3. The repair actor issues CHUNK_LOCK with
   CHUNK_LOCK_FLAGS_ADOPT and cla_adopt = { TRUE,
   cla_escrow_id = E1 }.  The data server
   validates identity and atomically transfers
   custody: E1 dissolves as a metadata-server escrow lock,
   the client owns the lock, the predecessor's
   payload and owner association survive intact,
   and E1 is retained as durable custody metadata
   on the client-owned lock (per
   {{sec-chunk_guard_mds}}).  Condition 2
   (continuous custody) is preserved through the
   adoption.

4. The repair actor issues CHUNK_HEADER_READ over
   chunk index 5.  The response shows chrr_owners
   as the (42, 7, 101) current generation and
   `chrr_predecessors[0]` as the (41, 7, 100)
   retained predecessor
   ({{sec-CHUNK_HEADER_READ}}).

5. The repair actor issues CHUNK_ROLLBACK naming
   the predecessor's triple (41, 7, 100).  The
   data server executes "Rollback of COMMITTED
   Chunks" case (a)
   ({{sec-CHUNK_ROLLBACK}}): the retained
   predecessor is restored as the current
   COMMITTED generation under its original triple
   (41, 7, 100), and the displaced successor's
   triple (42, 7, 101) is atomically invalidated
   ("Deletion Atomicity and Invalidated
   Triples").

6. The repair actor issues CHUNK_UNLOCK.  The
   client-owned lock is released; the preserved
   escrow_id4 custody metadata is cleared.

7. The repair actor returns NFS4_OK on the
   CB_CHUNK_REPAIR response with a co-indexed
   NFS4_OK in ccrr_range_status.  The metadata
   server issues CHUNK_ESCROW_RELEASE with
   cera_escrow_id = E1.  Because E1 was consumed
   by the adoption in step 3, the data server
   returns NFS4ERR_STALE_ESCROW; the metadata
   server interprets this as "the escrow was
   consumed by ADOPT and the callback response
   confirms completion," and clears its
   durable escrow-tuple record for (file, E1,
   {this data server}).

### Lost-Callback Branch {#sec-composed-rollback-lost}

Steps 1-6 proceed as above but the CB_CHUNK_REPAIR
response is lost in transit (data server restart or
network failure before the metadata server receives the
reply).  The metadata server never observes step-7
confirmation.  The repair actor's lock lease eventually
expires without an explicit release, and the data server
transitions the lock through the revocation-transfer path
(see {{sec-chunk_guard_mds}}): a new metadata-server escrow
lock is installed on the same range with the same
preserved escrow_id4 = E1.  On the next
CHUNK_ESCROW_ENUMERATE the metadata server observes the
reappeared E1 and reissues repair under it.

### Fallback Contrast (condition 1 fails) {#sec-composed-rollback-fallback}

Under an alternative setup where the metadata server did
NOT install a metadata-server escrow before the retention
scope ({{sec-system-model-retention-scope}}) released the
(41, 7, 100) predecessor, condition 1 fails.  By the time
repair is initiated the predecessor is ABSENT on the data
server, and the escrow the metadata server installs pins
only what still exists (there is no predecessor to pin).
The repair actor's CHUNK_LOCK / CHUNK_HEADER_READ sequence
discovers no retained predecessor for index 5.  A
subsequent CHUNK_ROLLBACK against the (41, 7, 100) triple
returns NFS4ERR_NO_PREDECESSOR
({{sec-NFS4ERR_NO_PREDECESSOR}}).  The client falls back
to CHUNK_WRITE_REPAIR, reconstructing authoritative bytes
from surviving data-server shards and writing them under
a new owner triple of its own choosing -- for example
(43, 7, 102).  The resulting COMMITTED generation carries
the new triple, NOT the released (41, 7, 100).

Any subsequent lifecycle operation that names the
released (41, 7, 100) triple returns NFS4ERR_NO_PREDECESSOR
-- the (41, 7, 100) association was released under the
retention scope, not by an explicit CHUNK_ROLLBACK delete
case within a live replay-cache window, so the
release-scope split at {{sec-NFS4ERR_NO_PREDECESSOR}}
routes to the NO_PREDECESSOR arm consistent with the
previous CHUNK_ROLLBACK outcome in this trace: the
fallback creates a new generation, it does not resurrect
the released predecessor.  When no authoritative source
exists for reconstruction, the fallback itself terminates
at NFS4ERR_PAYLOAD_LOST ({{sec-NFS4ERR_PAYLOAD_LOST}})
via CB_CHUNK_REPAIR.

# Encoding Chunk Mappings {#sec-encoding-chunk-bindings}

For FFV2_ENCODING_RS_VANDERMONDE, chunk_size is exactly the
shard size for all mirrors. The shard serialization is defined in
{{I-D.haynes-nfsv4-flexfiles-v2-rs-vandermonde}}.

For FFV2_ENCODING_XOR_PARITY, chunk_size equals shard_len
for every mirror in the layout. The shard serialization is
defined in {{I-D.haynes-nfsv4-flexfiles-v2-xor-parity}}.

For FFV2_ENCODING_LINUX_MD_RAID, chunk_size equals shard_len
for every mirror in the layout. The shard serialization is
defined in {{I-D.haynes-nfsv4-flexfiles-v2-linux-md-raid}}.

## Mojette Projection Chunk Mapping {#sec-mojette-chunk-binding}

Chunk sizing for variable-length projections:

: When a projection shard is written via `CHUNK_WRITE` /
  `CHUNK_FINALIZE` / `CHUNK_COMMIT`, the shard is divided into
  chunks by the following mapping.  Let `shard_bytes = B * W`
  be the projection shard's total byte size (where B is the
  number of bins per the B formula above
  ({{Section 3.9 of I-D.haynes-nfsv4-flexfiles-v2-mojette}} uses it) applied to the shard's
  direction (p, q) and the grid dimensions (P, Q)):

  - `num_chunks = ceil(shard_bytes / chunk_size)`
  - Chunk `j` (for j = 0..num_chunks-1) covers the shard byte
    range `[j * chunk_size, min((j+1) * chunk_size,
    shard_bytes))`.
  - The final chunk (chunk `num_chunks - 1`) MAY be shorter
    than `chunk_size` if `shard_bytes` is not a multiple of
    `chunk_size`; all other chunks are exactly `chunk_size`
    bytes.

The `chunk_size` value is a per-mirror parameter and does not
vary across the parity projections of a single file, even
though the shard sizes vary.  For a file with parity
projections of sizes `S_i = B_i * W`, the number of chunks per
shard is `ceil(S_i / chunk_size)` per shard. CHUNK_READ offsets are
chunk indices and follow the operation's ordinary short-read and EOF
rules in {{sec-CHUNK_READ}}. An expected projection's missing bytes
are handled by the existing reconstruction and repair rules; reading
past a projection's end alone does not establish payload loss.

# Security Considerations

The access-control and transport-security requirements in
{{I-D.haynes-nfsv4-flexfiles-v2}} apply to data operations in this document.

##  Checksum Integrity Scope {#sec-security-checksum-scope}

The checksum values carried in CHUNK_WRITE and returned from
CHUNK_READ defend against accidental data corruption during
storage or transmission -- bit flips on storage media, network
errors, software bugs in the erasure transform.  The threat
model an individual deployment achieves depends on which
checksum_algorithm4 ({{sec-checksum4}}) the metadata server
selects for the file's mirrors via ffv2m_checksum_algorithm
({{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}):

Bit-flip-class algorithms (CRC32, CRC32C, Fletcher4):
:  Detect accidental bit-level corruption with high
   probability.  Do NOT defend against an adversary who can
   modify the payload and recompute a valid checksum, because
   these algorithms are not cryptographic and the algorithm
   identifier and parameters are public.  Suitable when the
   threat model excludes adversaries on the wire and at rest.

Cryptographic-strength algorithms (SHA-256, SHA-512, BLAKE3):
:  Detect accidental corruption with cryptographic-strength
   collision resistance.  These are UNKEYED hashes carried
   alongside the payload on the wire, so they do NOT by
   themselves defend against an adversary who can modify a
   chunk and recompute a valid hash: the attacker knows the
   algorithm and can substitute a matching digest.  Content
   authentication against active adversaries requires a keyed
   MAC or signature scheme (e.g., RPCSEC_GSS_KRB5I,
   RPC-over-TLS with mutual authentication, or an
   application-layer signed manifest) applied at the trust
   boundary; the checksum mechanism defined here provides
   corruption detection, not content authentication.
   Suitable when chunks may be at rest on storage the
   deployment does not fully control and the deployment
   layers cryptographic transport or storage integrity on
   top of the checksum for adversarial protection.

CHECKSUM_ALG_NONE:
:  No protocol-level integrity check.  The deployment is
   relying on transport-layer integrity (RPC-over-TLS
   {{RFC9289}}, RPCSEC_GSS_KRB5I) or storage-layer integrity
   (filesystem checksums on the data server, RAID-level
   integrity) instead.  Suitable when those other layers are
   reliably present end-to-end and the per-chunk wire
   protection would be redundant.

Deployments requiring protection against active attackers
SHOULD select one of the cryptographic algorithms, OR use
CHECKSUM_ALG_NONE in conjunction with RPC-over-TLS
({{Section 20.1 of I-D.haynes-nfsv4-flexfiles-v2}}) or RPCSEC_GSS, whichever fits the deployment's
existing security architecture.

An authenticated client is in the "active attacker" role with
respect to its own chunks, in a restricted sense.  The data
server validates the checksum against the bytes the client
provided, so an authenticated client that chooses to send
semantically-invalid bytes with a correctly computed checksum will
have those bytes accepted.  The residual risk differs per
authentication model:

-  Under AUTH_SYS with loose coupling, file access uses the
   synthetic credentials. Clients enforce their layout-assigned
   writer tags and repair designations. RPC-over-TLS can protect
   the connection but does not authenticate those metadata-server
   assignments or replace the cooperative client trust model.

-  Under trusted or backend-only coupling, the data server enforces
   that model's principal, grant, and writer-binding checks.
   RPCSEC_GSS or TLS protection does not substitute for those
   authorization checks. Applications requiring validation of
   authorized writers' content still need application-level checks.

Flexible file v2 layout does not attempt to defend against this
authenticated-but-malicious case.  The checksum mechanism is a
transport-integrity check, not a content-integrity check; the
system trust model assumes that an authenticated principal is
entitled to destroy the content of chunks it owns.

##  Chunk Lock and Lease Expiry

Trusted grant expiry and revocation preserve lock custody through
metadata server escrow under {{Section 4.4.8 of I-D.haynes-nfsv4-flexfiles-v2}}.
The repair and adoption rules provide the controlled release path.
Backend-only coupling follows its control protocol. Loose coupling
uses the synthetic-credential fence and drain barrier followed by
explicit escrow/repair settlement. All models preserve the same
chunk-lock continuity invariant. Timer expiration alone is not a
repair-completion event.

##  Error Code Information Disclosure

The new error codes NFS4ERR_CHUNK_LOCKED (10099) and
NFS4ERR_PAYLOAD_NOT_ATOMIC (10098) convey information about
chunk state to the caller.  Both of these errors MAY be returned
to callers whose credentials have not been verified by the data
server (e.g., when the AUTH_SYS uid presented does not match the
synthetic uid on the data file).  The information they reveal --
that a chunk is locked, or that a CRC mismatch occurred -- does
not directly disclose file contents but may indicate concurrent
write activity.  Implementations that are concerned about this
level of disclosure SHOULD require that CHUNK operations
only succeed after credential verification and return
NFS4ERR_ACCESS for unverified callers rather than the more
specific error codes.

This document adds NFS4ERR_NO_PREDECESSOR (10103),
NFS4ERR_NO_ADOPTABLE_LOCK (10104), NFS4ERR_STALE_ESCROW (10105),
NFS4ERR_STALE_MDS_EPOCH (10106), and NFS4ERR_PARTIAL (10107).
All five reveal control-plane or discovery state that a
compromised or curious caller could aggregate into a picture of
which files are under repair, which are pinned, and which epoch
is current.  A data server SHOULD enforce presenter
authorization before returning any of these codes so that an
unauthorized caller receives NFS4ERR_ACCESS rather than the
specific state indicator.  In particular, NFS4ERR_STALE_MDS_EPOCH
and unknown-profile NFS4ERR_NOTSUPP on CHUNK_ESCROW_TAKEOVER are
gated behind presenter authorization by the strict evaluation
order in {{sec-proof-profile}}; that ordering is a security
requirement, not merely a diagnostic preference.

##  Escrow Control Plane and Incarnation Proofs {#sec-security-escrow}

This document's escrow control plane introduces four operations
(CHUNK_ESCROW_INSTALL, CHUNK_ESCROW_RELEASE,
CHUNK_ESCROW_ENUMERATE, CHUNK_ESCROW_TAKEOVER --
{{sec-CHUNK_ESCROW_INSTALL}} through
{{sec-CHUNK_ESCROW_TAKEOVER}}) and one proof envelope
({{sec-proof-profile}}) whose security properties merit
dedicated treatment.

###  Authorization scope

CHUNK_ESCROW_INSTALL, CHUNK_ESCROW_RELEASE, and
CHUNK_ESCROW_ENUMERATE MUST be invoked only by the metadata
server currently holding the incarnation lease.  A data server
MUST authenticate the presenter via RPCSEC_GSS
({{RFC7861}}) and verify the presenter's principal against
the deployment-configured metadata-server principal(s) for
the file's device before accepting any escrow-family
operation; presenter authorization failure returns
NFS4ERR_ACCESS with no side effect on escrow state.  This
authorization is orthogonal to the ordinary client-facing
NFSv4 access controls: an authenticated pNFS client's
credentials MUST NOT authorize an escrow-family operation
even if the client is otherwise permitted to read or write
the file.  A data server that receives any escrow-family
operation on a session belonging to a non-metadata-server
principal MUST reject with NFS4ERR_ACCESS or NFS4ERR_PERM
per the ordinary NFSv4 rules.

###  Trust anchor lifecycle

The proof profile depends on a deployment-provisioned trust
anchor at each data server ({{sec-proof-profile}} "Trust
Anchor Provisioning").  Anchor compromise permits an
adversary to forge incarnation-lease tokens and stage
takeovers of the escrow control plane; anchor
unavailability blocks legitimate takeovers and inhibits
recovery from an incarnation failure.  Deployments SHOULD:

- provision separate anchors per proof profile so revocation
  of one profile does not require replacing keys for others;
- rotate anchors on a schedule consistent with the
  authority's own key-management posture (this specification
  does not mandate a rotation interval); and
- retain the ability to revoke an anchor out-of-band without
  requiring a wire-level protocol message, because a
  compromised anchor's tokens will otherwise satisfy the
  data server's strict-ordering checks by construction.

An incarnation-lease authority MUST NOT delegate signing to
any component the metadata server can spoof; the security of
the proof mechanism rests on the assumption that the
authority is a distinct entity from any metadata server and
can independently attest current single writer ownership.

###  Replay-cache exhaustion and durability

The token_id replay cache at the data server
({{sec-proof-profile}} "Presentation and Verification") is a
finite resource.  A hostile presenter that can obtain many
valid tokens for the same profile MAY attempt to grow the
cache without bound.  A data server SHOULD bound the cache
size and expire entries no later than their token's
expires_at; entries older than the longest admissible
issued_at-to-expires_at window MAY be evicted.  Eviction
does not sacrifice lost-response recovery: the byte-identical
uncertain-completion recovery path
({{sec-CHUNK_ESCROW_TAKEOVER-uncertain-completion}})
recognizes both the cache-hit and the cache-miss form of
the same reissue, so a token whose replay entry has aged
out still resolves to NFS4_OK when its ceta_new_epoch
equals the data server's currently-recorded epoch and its
ceta_expected_prior_epoch is strictly prior.  A hostile
presenter cannot exploit the cache-miss form to advance
the epoch: proof verification still gates on the token's
signature and principal, and once a subsequent successful
TAKEOVER advances past ceta_new_epoch the reissue no
longer satisfies the postcondition-equivalent predicates.

Data servers that persist the token_id cache across restart
MUST persist and evict entries coherently with expires_at
values.  A data server that does not persist the cache
returns to the freshly-initialized state after restart;
lost-response reissues still resolve through the cache-miss
form of the uncertain-completion recovery path.

###  Discovery information disclosure

CHUNK_ESCROW_ENUMERATE and the CHUNK_HEADER_READ
predecessor arm ({{sec-CHUNK_HEADER_READ}}) disclose
control-plane and discovery information.
CHUNK_ESCROW_ENUMERATE is gated behind the escrow-role
authorization above; CHUNK_HEADER_READ's predecessor list is
available to any pNFS client holding a valid layout for the
file.  A deployment where predecessor identity is itself
sensitive (for example, because owner triples encode
information about the writer's identity that ordinary read
authorization does not disclose) SHOULD scope the layout so
that only appropriately-authorized clients can obtain it.
The specification does not require the data server to
suppress predecessor disclosure on a per-client basis; where
that is required, deploy at the layout-authorization layer.

###  Resource exhaustion via long-lived escrows

A compromised or faulty metadata server can install an
arbitrary number of long-lived metadata-server escrow locks via
CHUNK_ESCROW_INSTALL, each of which forces retention of a
predecessor generation the data server would otherwise
release under the retention scope rule
({{sec-system-model-retention-scope}}).  Sustained abuse
could exhaust data-server storage.  A data server MAY apply
implementation-defined admission control on the total number
of metadata-server escrow locks it holds concurrently, rejecting further
CHUNK_ESCROW_INSTALL with NFS4ERR_SERVERFAULT or a
resource-exhaustion error when the bound is reached; the
metadata server can then release older escrows or wait for
their natural completion before retrying.  This
specification does not prescribe a concrete bound; the
choice is deployment-local and interacts with the
data-server's storage-management policy.

###  Consequence of losing durable adopted-lock escrow identity

The client-owned lock that adopted a metadata-server escrow retains the
adopted escrow_id4 as durable custody metadata per
{{sec-chunk_guard_mds}}; on data-server restart this
metadata must survive so a subsequent revocation-transfer
re-emits the same identity.  A data server that fails to
persist the adopted escrow_id4 (whether by implementation
defect or storage corruption) forces the metadata server's
tuple bookkeeping into an unresolvable state: the recovered
metadata-server escrow appears with a fresh identity that no durable
tuple matches, and the composed rollback guarantee
({{sec-composed-rollback}}) is broken for repairs that
crossed the restart.  A deployment SHOULD monitor for
missing-adopted-id events and treat them as a data-server
failure requiring operator investigation.

# IANA Considerations {#iana-chunks}

This document requests allocation of attribute 90,
FATTR4_CHUNKED_DATA_FILE, as specified in
{{sec-fattr4_chunked_data_file}}. The error definitions and
operation and callback dispatch amendments in this document
retain their assigned numeric values.

IANA is requested to allocate the following values in the
NFSv4 operation, callback operation, and error registries.

## Operation Assignments

| Name | Value |
| --- | ---: |
| OP_CHUNK_COMMIT | 78 |
| OP_CHUNK_ERROR | 79 |
| OP_CHUNK_FINALIZE | 80 |
| OP_CHUNK_HEADER_READ | 81 |
| OP_CHUNK_LOCK | 82 |
| OP_CHUNK_READ | 83 |
| OP_CHUNK_REPAIRED | 84 |
| OP_CHUNK_ROLLBACK | 85 |
| OP_CHUNK_UNLOCK | 86 |
| OP_CHUNK_WRITE | 87 |
| OP_CHUNK_WRITE_REPAIR | 88 |
| OP_CHUNK_ESCROW_INSTALL | 92 |
| OP_CHUNK_ESCROW_RELEASE | 93 |
| OP_CHUNK_ESCROW_ENUMERATE | 94 |
| OP_CHUNK_ESCROW_TAKEOVER | 95 |

## Callback Operation Assignment

| Name | Value |
| --- | ---: |
| OP_CB_CHUNK_REPAIR | 16 |

## Error Assignments

| Name | Value |
| --- | ---: |
| NFS4ERR_ENCODING_NOT_SUPPORTED | 10097 |
| NFS4ERR_PAYLOAD_NOT_ATOMIC | 10098 |
| NFS4ERR_CHUNK_LOCKED | 10099 |
| NFS4ERR_CHUNK_GUARDED | 10100 |
| NFS4ERR_PAYLOAD_LOST | 10101 |
| NFS4ERR_LAYOUT_CHECKSUM_NOT_SUPPORTED | 10102 |
| NFS4ERR_NO_PREDECESSOR | 10103 |
| NFS4ERR_NO_ADOPTABLE_LOCK | 10104 |
| NFS4ERR_STALE_ESCROW | 10105 |
| NFS4ERR_STALE_MDS_EPOCH | 10106 |
| NFS4ERR_PARTIAL | 10107 |

##  Checksum Algorithm Registry {#iana-checksum-algorithms}

This document introduces the "Flexible File Version 2
Layout Type Checksum Algorithm Registry".  Values in this
registry name the checksum_algorithm4
({{sec-checksum4}}) carried in checksum4 on the wire and
selected per-mirror via ffv2m_checksum_algorithm
({{Section 6.9 of I-D.haynes-nfsv4-flexfiles-v2}}).

The registry uses a 32-bit value space.  Registration
policy is Specification Required {{RFC8126}}; the Designated
Expert reviews each request for:

-  a complete and publicly available specification of the
   algorithm sufficient for independent interoperable
   implementations;

-  the exact length of the cs_value field for this
   algorithm (a single registered length per algorithm;
   variable-length variants register separately);

-  collision risk against existing registrations (the
   Expert MAY decline to register an algorithm whose
   output overlaps substantially with an existing
   registration).

Initial registrations are listed in
{{tbl-checksum-algorithms}}.

 | Name | Value | cs_value bytes | Class | RFC |
 | ---
 | CHECKSUM_ALG_NONE      | 0 | 0  | none           | RFCTBD10 |
 | CHECKSUM_ALG_CRC32     | 1 | 4  | bit-flip       | RFCTBD10 |
 | CHECKSUM_ALG_CRC32C    | 2 | 4  | bit-flip       | RFCTBD10 |
 | CHECKSUM_ALG_FLETCHER4 | 3 | 32 | bit-flip       | RFCTBD10 |
 | CHECKSUM_ALG_SHA256    | 4 | 32 | cryptographic  | RFCTBD10 |
 | CHECKSUM_ALG_SHA512    | 5 | 64 | cryptographic  | RFCTBD10 |
 | CHECKSUM_ALG_BLAKE3    | 6 | 32 | cryptographic  | RFCTBD10 |
{: #tbl-checksum-algorithms title="Initial Checksum Algorithm Registrations"}

CHECKSUM_ALG_NONE (value 0) indicates that no
protocol-level checksum is computed.  The deployment relies
on transport-layer integrity (RPC-over-TLS, RPCSEC_GSS_KRB5I)
or storage-layer integrity instead; see
{{sec-security-checksum-scope}}.

CHECKSUM_ALG_CRC32 (value 1) is the CRC-32 algorithm
specified in {{ITU-V42}} Section 8.1.1.6.2 (the same CRC
used in Ethernet {{IEEE802-3}} Section 3.2.9, PNG
{{RFC2083}} Annex D, and zlib {{RFC1950}}).  Concrete
parameters, which two independent implementations MUST
agree on to interoperate: generator polynomial
`0x04C11DB7` (equivalently, the reflected form
`0xEDB88320`); initial register value `0xFFFFFFFF`; final
XOR value `0xFFFFFFFF`; input reflected; output reflected.
The 4-byte `cs_value` carries the CRC as a big-endian
integer.  Covered bytes follow the uniform coverage rule
in {{sec-checksum4}}, using the canonical representation for the
request, stored generation, or read response.  Deployments SHOULD prefer
CHECKSUM_ALG_CRC32C for new files since CRC32C is
hardware-accelerated on every modern CPU.

CHECKSUM_ALG_CRC32C (value 2) is the CRC-32 with the
Castagnoli polynomial specified in {{Section 12.1 of RFC3720}} and
adopted by {{Section 6.4 of RFC4960}} (SCTP), and also as the SSE4.2 /
ARMv8 / RISC-V CRC-32C hardware-acceleration instructions.  Concrete
parameters: generator polynomial `0x1EDC6F41` (equivalently, the
reflected form `0x82F63B78`); initial register value `0xFFFFFFFF`;
final XOR value `0xFFFFFFFF`; input reflected; output reflected.  The
4-byte `cs_value` carries the CRC as a big-endian integer.  Covered
bytes follow the uniform coverage rule in {{sec-checksum4}}.

CHECKSUM_ALG_FLETCHER4 (value 3) is the ZFS Fletcher4
variant as documented in the OpenZFS on-disk format
specification {{OPENZFS-FLETCHER4}}.  Covered bytes
follow the uniform coverage rule in {{sec-checksum4}};
this algorithm additionally requires the covered input
(the applicable canonical header followed by the raw payload) to be a multiple of 4 bytes, since the input is
processed as a sequence of little-endian 32-bit words.
Implementations that need to checksum a chunk whose
covered input is not a multiple of 4 bytes pad with zero
bytes and register the padded variant separately.
Concrete parameters: the four 64-bit accumulators `A`,
`B`, `C`, `D` are updated per word `wi` as
`A += wi; B += A; C += B; D += C` with 64-bit unsigned
wrap-around; the 32-byte `cs_value` is the concatenation
`A || B || C || D` with each accumulator serialized in
big-endian byte order.  Other Fletcher4 implementations
(different word width, different endianness, truncated
output) register separately.

CHECKSUM_ALG_SHA256 (value 4) and CHECKSUM_ALG_SHA512
(value 5) are the SHA-256 and SHA-512 hash algorithms
specified in {{FIPS-180-4}}, with output byte lengths 32
and 64 respectively.  The `cs_value` carries the hash
output in the byte order defined by {{FIPS-180-4}} Section
3.1 (most-significant word first, each word serialized
big-endian).  Covered bytes follow the uniform coverage
rule in {{sec-checksum4}}.

CHECKSUM_ALG_BLAKE3 (value 6) is the BLAKE3 hash algorithm
specified in {{BLAKE3-SPEC}} at its standard 32-byte
output length (BLAKE3 in its default mode, no keyed hash,
no key-derivation context, no XOF output at other
lengths).  Extended-output BLAKE3, keyed BLAKE3, and the
key-derivation mode register as separate algorithms.
Covered bytes follow the uniform coverage rule in
{{sec-checksum4}}; `cs_value` is the 32-byte hash output
in the byte order defined by {{BLAKE3-SPEC}} Section 2.4.

A checksum4 whose cs_value length does not match the
registered cs_value bytes for its cs_algorithm MUST be
rejected with NFS4ERR_INVAL.

The "Class" column in {{tbl-checksum-algorithms}} is
informational and indicates the threat model the algorithm
supports; see {{sec-security-checksum-scope}}.

##  Proof-Profile Registry {#iana-proof-profile}

This document introduces the "Flexible File Version 2
Proof-Profile Registry".  Values in this registry name
the proof_profile_id4 ({{sec-proof-profile}}) that a
metadata server presents in CHUNK_ESCROW_TAKEOVER to identify which
incarnation-lease proof format the accompanying
ceta_proof_data carries.

The registry uses a 32-bit value space.  Registration
policy is Specification Required {{RFC8126}}; the
Designated Expert reviews each request for:

-  a complete and publicly available specification of
   the proof format sufficient for independent
   interoperable implementations (envelope, signature
   algorithm, payload field set, replay-cache
   semantics, and expiry handling);

-  compatibility with the strict evaluation ordering
   specified in {{sec-proof-profile}} (session replay
   -> presenter authorization -> profile support ->
   proof verification -> epoch compare-and-advance);
   a registration whose verification cannot be
   evaluated after presenter authorization MUST be
   declined;

-  a clear statement of the trust anchor the profile
   relies on (deployment-provisioned public key set,
   Kerberos KDC, etc.), and whether the profile
   requires wire negotiation of any parameter (a
   profile that requires wire negotiation not
   defined in this document or its cited references
   MUST be declined).

Initial registrations are listed in
{{tbl-proof-profiles}}.

 | Name                                | Value | Reference |
 | ---
 | PROOF_PROFILE_UNSPECIFIED           | 0     | Reserved sentinel; see {{sec-proof-profile}} |
 | PROOF_PROFILE_HA_AUTHORITY_ED25519  | 1     | {{sec-proof-profile}} "Mandatory-to-Implement Profile" |
{: #tbl-proof-profiles title="Initial Proof-Profile Registrations"}

Additional profiles named in
{{sec-proof-profile}} (ECDSA-P256 alg -7,
RSASSA-PSS-SHA256 alg -37) MAY be added later per
the Specification Required policy above.

The value range 0xC0000000 to 0xFFFFFFFF is
reserved for Private Use per {{Section 4.1 of RFC8126}}; deployments
MAY assign values from this range for experimental, vendor-specific,
or private profiles without IANA registration, but such values MUST
NOT be presented on interoperability boundaries and this specification
makes no compatibility guarantees for them.

# XDR Assembly

The layout and chunk declarations are interdependent. Extract the
sentinel-marked declarations from both {{I-D.haynes-nfsv4-flexfiles-v2}} and
this document and insert them into the appropriate
parts of the NFSv4.2 XDR in {{RFC7863}}. Order declarations by their
type dependencies before compilation; concatenating either document
to the base file is insufficient. The operation and callback
dispatch blocks amend existing unions rather than define new ones.
The trusted stateid protocol supplies its own declarations and
dispatch amendments in {{I-D.haynes-nfsv4-trusted-stateids}}.

--- back

# Acknowledgments
{:numbered="false"}

The contributors to the original flexible file v2 layout draft
made these specifications possible. The full acknowledgments
appear in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.
