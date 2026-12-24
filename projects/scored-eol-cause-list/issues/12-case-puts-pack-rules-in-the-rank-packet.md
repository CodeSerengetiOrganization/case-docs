# CASE puts pack rules in the rank packet

**Depends on:** E4. After E4, CASE checks packet evidence on the rank reply.  
**Tech note:** [note 21](../../../../project-vector/notes/casepath/21-packet-evidence-only-no-general-knowledge.md)

A pack rule is CASE-owned plant procedure text. A rule id is the id of that pack rule.
Example pack rule: heavy RH, prefer icing.
This cut puts pack rules in the rank packet. The model can cite a rule id from this packet.
Issue 07 does not deliver pack rules. After E4, this packet has solved case cites only.
