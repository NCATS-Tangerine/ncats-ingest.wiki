A place to put notes related to drug identifiers and their provenance, mapping, and policies.

**NDCs**
NDCs have been problematic because of the format, which is not always uniformly represented in data sets.
 
Example
DC - National Drug CodeFor example, the NDC for a 100-count bottle of Prozac 20 mg is 0777-3105-02. The first segment of numbers identifies the labeler. In this case, the labeler code "00777" is for Dista Products Company, the labeler of Prozac. The second segment, the product code, identifies the specific strength, dosage form (i.e, capsule, tablet, liquid) and formulation of a drug for a specific manufacturer. In our case, "3105" identifies that this dosage form is a capsule. The third segment is the package code, and it identifies package sizes and types. Our example shows that the package code "02" for this bottle of Prozac identifies that 100 capsules are in the bottle. 

RxNorm does some normalization on those variations –  From RxNorm documentation: https://www.nlm.nih.gov/research/umls/rxnorm/docs/2012/rxnorm_doco_full_2012-1.html
 
6.0 Normalizing NDC codes in RxNorm
RxNorm currently distributes NDC data from six different sources - GS, MMSL, MTHFDA, MTHSPL, NDDF, and VANDF. Each of these sources provides NDC codes in a different format. Examples of these include a 14 digit "6-4-2" format, 10 digit "5-3-2", "4-4-2" or "5-4-1" formats, 12 digits with no dashes format, and the 11 digit, no dashes HIPAA format.
 
6.1 Examples of NDC code normalizations:
Source-asserted NDC attribute
Normalized NLM-asserted NDC attribute

000406-0522-05
00406052205

000406052201
00406052201

054868-5338-*3
54868533803

0591-0933-01
00591093301

60951-700-85
60951070085
