This section of the wiki contains practical implementation notes and content.

***
WARNING: This information is provided for TESTING and EXPERIMENTAL PURPOSES ONLY. The OID Directory I-D series is not yet an approved standard.
***

### Implementation Limitations

The content in this section largely favors OpenDJ, 389DS and OpenLDAP directory implementations, with some minor references to Apache DS and Isode.  Due to limitations in the various implementations, or other factors, there are some significant caveats that adopters should keep in mind.

  - OpenLDAP (latest attempt was version 2.6.8 by way of a manual build)
    - The `collect` overlay (for Collective Attribute, RFC 3671, support) is non-functional and unsurprisingly has zero (0) unit tests present within their otherwise robust test suite
    - The `administrativeRole` attribute type is explicitly NOT implemented
    - Neither Name Forms nor DIT Structure Rules are supported
  - 389DS (latest attempt was version 3.1.1 through a GitHub clone)
    - No Collective Attribute or SubtreeSpecification (RFC 3672) support is present, and Class-Of-Service is _not_ a complete substitute, but may be effective
    - Neither Name Forms nor DIT Structure Rules are supported
  - Apache DS
    - Neither Name Forms nor DIT Structure Rules are supported
    - Documentation is practically nonexistent
    - Tests of Apache DS have historically yielded _unusually_ poor performance with Collective Attributes
  - Isode is **prohibitively** costly in a manner that defies belief
    - Yes, even for a DEV license
  - OpenDJ (using version 4.7.0 from [OpenDJ's GitHub repository](https://github.com/OpenIdentityPlatform/OpenDJ))
    - Collective Attributes and SubtreeSpecification are supported
    - Name Forms and DIT Structure Rules are supported
    - Documentation is fair, and covers a few important areas with reasonable coverage; an in-depth analysis has not yet been performed
    - Deep level performance testing has not yet been conducted with respect to the I-D series

Of the implementations above, only Isode, OpenDJ and Apache DS offer Collective Attribute and SubtreeSpecification support in a manner that is generally compliant with these standards.

For Name Forms and DIT Structure Rules, only Isode and OpenDJ offer support.

As outlined [here](https://www.openldap.org/faq/data/cache/1474.html), OpenLDAP _can_ allow "faux" DIT Structure Rule behavior by way of specialized ACLs. But while this can produce a similar effect, use of ACLs in this context -- in any software implementation -- seems like a cheap fix of unjustified risk.

ACLs are meant to control access to DIT content; NOT to effect behavioral changes to the DSA. More uses for ACLs open them up to more changes, which increases the risk of denying access to needed data, or (worse) disclosing content to inappropriate parties.  Just because ACLs have the secondary benefit of effecting such changes does not mean they should be used in that manner.
