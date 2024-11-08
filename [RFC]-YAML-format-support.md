## Proposition

Support YAML as a representation format in YTsaurus. E.g.:

```
$ yt get //path/to/chunk --format yaml
id: 7b7-154e6-13440191-489067e7
type: table
ref_counter: 1
foreign: false
native_cell_tag: 4932
revision: 8482560616109
acl: []
owner: max
path: null
key: squirrels
creation_time: '2023-12-06T22:03:43.498610Z'
modification_time: '2023-12-06T22:20:05.142350Z'
access_time: '2024-11-05T23:39:45.599145Z'
access_counter: 1012
resource_usage:
  node_count: 1
  chunk_count: 1
  disk_space_per_medium:
    default: 560736
  disk_space: 560736
  chunk_host_cell_master_memory: 0
  master_memory: 0
  detailed_master_memory:
    nodes: 0
    chunks: 0
    attributes: 0
    tablets: 0
    schemas: 0
  tablet_count: 0
  tablet_static_memory: 0
recursive_resource_usage: null
...
```

On a storage level, we still store structured information in form of YSON, as it is a foundational concept for YTsaurus. This would inevitably create slight discrepancies between the saved and loaded YAMLs, which are described in more details in a corresponding section of this document.

As a less important but still interesting detail, a support of YAML as a tabular streaming format can be introduced, utilizing the multi-document YAML [feature](https://yaml.org/spec/1.2.2/#92-streams), which is similar by its nature to YSON "list fragment" type.

## Rationale

As of 2024, [YAML](https://yaml.org/) became standard de-facto for human-readable document-like (meta-)documents. A short list of widespread applications of YAML:
* k8s object specs: https://kubernetes.io/docs/concepts/overview/working-with-objects/
* workflows on GitHub: https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
* workflows on GCP: https://cloud.google.com/dataproc/docs/concepts/workflows/use-yamls

In YT ecosystem the main format for document-like objects is YSON. Comparing to YSON, YAML is more friendly for human reader and editor due to its:
* compactness (less brackets => less lines)
* support of comments
* syntactic sugar of anchors allowing to easily repeat recurring parts of a document (i.e. a configuration of logging)

Judging by TractoAI experience, users coming from the cloud world are mostly used to expressing IaC in form of YAMLs, and to them usage of YSON would feel unjustified (yet another proprietary format), and usage of JSON would feel as a step back comparing to the convenience of YAML.

## Dealing with mismatches between YAML and YSON

**Support of YSON attributes**: attributes are a thing in YSON, but not in YAML.
**Solution**: See more details in a separate section dedicated to attribute representation.

In fact, this is the only part of YSON which is not expressible in YAML. As for YAML -> YSON embedding, we propose sticking to compromises that are often utilized by storages with JSON storage and support of YAML as representation format. In essense, these storages render YAML to JSON and forget the original syntactic sugar of YAML; when queried in YAML, they YAML-prettify the stored JSON.

For the reference, see this ChatGPT conversation: https://chatgpt.com/share/672ab052-0070-800a-9fd8-9ec5fd772687

Let us highlight a number of YAML features that are not supported in YSON.

**YAML comments**: similar to k8s over etcd, they are dropped on writing to the storage.
**Solution**: drop comments, as they are not a part of 
**Discarded alternative sort-of-hacky-solution** -- embed comments as attributes on the YSON node they precede to; this is not an ideal solution and would break various applications that do not expect nodes with attributes here and there. This also contradicts the YAML spec, which [states](https://yaml.org/spec/1.2.2/#66-comments) that comments are a presentation detail and not a part of the content.

**YAML [aliases and anchors](https://yaml.org/spec/1.2.2/#71-alias-nodes)**.
**Solution**: dereference anchors upon writing.

## Implementation notes

https://yaml.org/ recommends 4 frameworks: 
- [libfyaml](https://github.com/pantoniou/libfyaml)      # "C" YAML 1.2 processor (YTS)
- [libyaml](http://pyyaml.org/wiki/LibYAML)       # "C" Fast YAML 1.1 (YTS)
- [libcyaml](https://github.com/tlsa/libcyaml)      # YAML de/serialization of C data (using libyaml)
- [yaml-cpp](https://github.com/jbeder/yaml-cpp/)      # C++ YAML 1.2 implementation

**libfyaml**: 
* originated in 2019
* sort of alive
* supports SAX-like event streaming API
* quite bloated interface (with lots of unnecessary details, such as DOM-like model, support of coloring events through the
* claims to be zero-copy and fast - has to be additionally validated, which is hard with the bloated interface and lack of documentation
* unresolved ill-licensing issue - claims to be MIT, but in fact contains copy-pasted Linux kernel implementation of a linked list, which is GPL-licensed: https://github.com/pantoniou/libfyaml/issues/63; despite being reported in 2022 and presence of two fixing PRs (both for marking whole code base as GPL and for rewriting the poisonous code), nothing happens
* under yamaker - contains [patch](https://github.com/ydb-platform/ydb/blob/main/contrib/libs/libfyaml/.yandex_meta/pr0064-remove-gpl-code.patch) from YDB to remove GPL code, though it makes the original code still be exported as a part of YDB repo :) not sure if it helps with the licensing issue
* the most YAML 1.2 compliant implementation out there
* present in YDB repo, but not in YTsaurus repo
* lack of knowledge of YAML schema specification, i.e. treats all scalars as strings

**libyaml**:
* originally the first implementation
* compliant with YAML 1.1, mostly compliant with YAML 1.2 (except for minor backwards-incompatible stuff, such as interpretation of "yes" literal as boolean true)
* not really active (~year-long gaps in activity)
* supported by the same person that maintains the main testset for YAML spec compliance
* supports SAX-like event streaming API
* makes lots of extra allocations (each event contains owns its strings which must be allocated and deallocated on heap)
* under yamaker
* already present in YTsaurus repo
* concise well-documented C-style interface
* lack of knowledge of YAML schema specification, i.e. treats all scalars as strings

**libcyaml**:
* YSON struct-like API on top of YAML, not really applicable in our case

**yaml-cpp**:
* lack of documentation in the interface
* bloated interfaces using C++ streams
* reportedly bad quality of API: https://www.reddit.com/r/cpp_questions/comments/m7hbvq/modern_yaml_library_with_clear_docs/
* stream-like public API only for writing, not for parsing
* knows something YAML schema, i.e. is able to distinguish int from string
* under yamaker

----

Resume: libfyaml and libyaml look like preferable options. 

I would start on libyaml considering that it allows fast prototyping and is the most well-tested implementation out there, despite it being less efficient.

If performance ever becomes a bottleneck, we may gradually change our implementation to libfyaml, as libfyaml seems to be quite inspired by libyaml.

Also I am not fond of libfyaml's maintainer attitude towards the licensing issue.

## Type system

On a syntactic level, any value can be prepended with a tag, which defines how a value should be interpreted by an application. Though, YAMLs are typically not containing tags for each value, which requires defining the rules of type deduction.

Type semantics of YAML document is a responsibility of an application, which chooses one of YAML [schemas](https://yaml.org/spec/1.2.2/#chapter-10-recommended-schemas). YAML schema defines the set of known tags and the rules of deduction for non-specific tags.

YAML standard defines failsafe schema which treats all scalars as strings and its two extensions - JSON schema and Core schema, which define regexps for deducing non-specific tags. From what I see, most applications comply to Core schema, in particular Go and Python standard YAML libraries conform Core schema [regexps](https://yaml.org/spec/1.2.2/#1032-tag-resolution) when parsing YAMLs into native data types.

We would utilize an approach similar to Python and Go YAML libraries:
* on parsing, deduce non-specific tags using Core schema regexps
* on serializing, omit tags if YSON type coincides with the tag that would be deduced by Core schema regexps.

## Attribute representation

Contrary to YT JSON format, we will not represent node with attributes as a map with keys `$attributes` and `$value`. Reason for that is quite tricky.

In YAML map keys [do not have order](https://yaml.org/spec/1.2.2/#3221-mapping-key-order). It means that, while parsing the YAML input, we may encounter `$value` key before `$attributes`. This turns out to be a serious flaw, as it essentially breaks the possibility of one-pass stream-like convertation, as one must feed attributes strictly before the value to the underlying YSON consumer.

Moreover, JSON format has exactly the same issue, and in our code base JSON -> YSON convertation is done suboptimally via node materialization.

We do not want to avoid this problem from JSON, therefore we will represent node with attributes as a 2-element sequence instead of a mapping. The sequence will be tagged with `!yt/attrnode` tag to distinguish node with attributes from a regular list. 

Example:
```
YSON:
{
    "foo" = <
        "x" = 1;
        "y" = 2;
    > {
        "bar" = 3;
    };
}
YAML:
foo: !yt/attrnode
- x: 1
  y: 2
- bar: 3
```

## Revisions

06.11.2024: original version
08.11.2024: representation of attributes changed 