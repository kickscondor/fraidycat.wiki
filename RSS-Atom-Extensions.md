The XML Namespaces URI [W3C.REC-xml-names-19990114] for the XML elements and attributes described in this specification is: http://fraidyc.at/ext/1.0

In this document, the namespace prefix "fc:" is used for the above Namespace URI.  Note that the choice of namespace prefix is arbitrary and not semantically significant.

# The 'status' Extension Element

The "status" element contains an ephemeral notice, indicating the current activity at this resource. So, in the case of a blog feed, a "status" can contain a pinned post, an Instagram-style story or a livestream status. To avoid having existing feed readers treat these items as incoming entries, a separate `fc:status` element has been created, very similar to the existing `atom:entry` tag.

    <feed xmlns="http://www.w3.org/2005/Atom" xml:fc="http://fraidyc.at/ext/1.0">
      <fc:status type="live">
      </fc:status>
    </feed>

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

    type = attribute type { "info" | "pinned" | "urgent" | "live" }?