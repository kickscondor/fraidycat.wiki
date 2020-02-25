The XML Namespaces URI [W3C.REC-xml-names-19990114] for the XML elements and attributes described in this specification is: http://fraidyc.at/ext/1.0

In this document, the namespace prefix "fc:" is used for the above Namespace URI.  Note that the choice of namespace prefix is arbitrary and not semantically significant.

# The 'status' Extension Element

The "status" element contains an ephemeral notice, indicating the current activity at this resource. So, in the case of a blog feed, a "status" can contain a pinned post or a livestream status.

# RELAX NG Compact Schema

This appendix is informative.

    status =
       element fc:status {
         atomCommonAttributes,
         type,
         label?,
         (atomAuthor*
         & atomCategory*
         & atomContent?
         & atomContributor*
         & atomId
         & atomLink*
         & atomPublished?
         & atomRights?
         & atomSource?
         & atomSummary?
         & atomTitle
         & atomUpdated
         & extensionElement*)
       }

    type = attribute type { fraidycatStatusType }
    source = attribute source { "live" | "pinned" | "urgent" }