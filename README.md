This Advertising_Pornography readme.txt file was generated on 2026-02-09 by Sarah Bull

**GENERAL INFORMATION**

1\. Title of Dataset: Advertising Pornography, 1822-1870

2\. Author Information  
 A. Principal Investigator Contact Information  
  Name: Sarah Bull
  Institution: Toronto Metropolitan University 
  Address: Department of English, Toronto Metropolitan University, 350 Victoria Street, Toronto, Ontario, Canada, M5B 2K3
  Email: sarah.bull@torontomu.ca

3\. Date of data collection: 2025—01—22 to 2025-05-30

4\. Geographic location of data collection: Toronto, Canada

5\. Information about funding sources that supported the collection of the data: This was an unfunded project.

**SHARING/ACCESS INFORMATION**

1\. Licenses/restrictions placed on the data: CC BY 4.0

2\. Links to other publicly accessible locations of the data: 
https://datacommons.princeton.edu/discovery/catalog/doi-10-34770-9xd0-3p75

3\. Data source:

The data is derived from scans of published catalogues held by 
1) Lilly Library, Indiana, USA (14 catalogues) 
2) Kinsey Institute Library and Special Collections, Indiana, USA (1 catalogue) 
3) Harry Ransom Center, Texas, USA (1 catalogue) 
4) Wellcome Library, London, UK (1 catalogue) 
5) British Library, London, UK (1 catalogue)

and 

6) digitized historical periodicals made available through the _British Newspaper Archive_ (<https://www.britishnewspaperarchive.co.uk/>)

The full bibliographic information for these sources is included in Catalogue_Metadata.csv and Advertisement_Metadata.csv. All of the sources were published before 1871 and are in the public domain. Each organizations that provided access to the sources was consulted prior to publication.

**DATA & FILE OVERVIEW**

1\. File List:

1) Data_Essay.md | Provides a detailed discussion of the dataset, including the rationale for its creation, how it was created (methodology), its uses, its limitations, and ethical considerations. 
2) README.md | This file.
3) Catalogue_Metadata.csv | Contains metadata for 18 sales catalogues
4) Catalogue_Items.csv | Contains data from information in 18 sales catalogues and metadata related to the information
5) Catalogue_Dating_and_Attribution.md | Provides detailed account of how sales catalogues were dated and attributed
6) Advertisement_Metadata.csv | Contains metadata for 571 periodical advertisements
7) Advertisement_Items.csv | Contains 

2\. Relationship between files: 
_Advertising Pornography, 1822-1870_ contains two pairs of CSV files. Catalogue_Metadata.csv and Catalogue_Items.csv contain metadata and data related to eighteen sales catalogues. This pair of files is titled _Sales Catalogues, 1840-1856_.Advertisement_Metadata.csv and Advertisement_Items.csv contain metadata and data related to 581 periodical advertisements. This pair of files is titled _Periodical Advertising, 1822-1870_. Although _Sales Catalogues, 1840-1856_ and _Periodical Advertising, 1822-1870_ contain data and metadata related to very different kinds of sources, they are interoperable, sharing a number of fields and controlled vocabularies.

Catalogue_Dating_and_Attribution.md explains the origin of some of the metadata in Catalogue_Metadata.csv

3\. Additional related data collected that was not included in the current data package: Not applicable.

4\. Are there multiple versions of the dataset?

There is presently one version of the dataset. Minor updates and corrections will be made up to three times a year and rapidly released on GitHub at https://github.com/sarahebull/advertising_pornography_1822_to_1870. If a new version with major changes is called for in the future, separate peer review and publication of the new version of the dataset will be sought under a new DOI.

**METHODOLOGICAL INFORMATION**

1\. Description of methods used for collection/generation of data. 

The data was derived from scans of 18 printed sales catalogues from the Lilly Library's Michael Sadleir Collection of Ephemera, 1748–1887 (14 catalogues), the Kinsey Institute Library and Special Collections (1 catalogue), the Harry Ransom Center (1 catalogue), the Wellcome Library (1), and the British Library (1), and 581 periodical advertisements. 579 were collected from digitized versions of historical periodicals through the _British Newspaper Archive_, and 2 appeared in the Sportsman's Magazine of Life in London and the Country (London: E. Dipple, 1845), digitized by Google.

Catalogues were transcribed from scans acquired during previous research. Advertisements were located using keyword searches for names, titles, addresses, and trade-related terms, supplemented by manual browsing of likely periodicals. A full account of the data collection process is located in Data_Essay.md.

2\. Methods for processing the data:

Catalogue text was transcribed, checked against original scans, and entered into an Excel file with two sheets (Catalogue_Metadata.csv and Catalogue_Items.csv), and metadata fields were filled in. 8 catalogues were initially transcribed using automated text recognition via Claude 3.7 Sonnet. To ensure that no data was erased, modified in ways that were not intended, or hallucinated, all transcriptions done by Claude 3.7 Sonnet were hand-checked against scans twice (once after generation, once after spreadsheet entry). 10 catalogues with type too small or blurred for accurate automated recognition were transcribed entirely by hand and checked against scans twice. Spelling and typographical errors in originals were preserved as historical evidence; some are flagged with [\sic] or corrected spellings in square brackets. Items were classified by format and genre following how items were represented in the catalogues.

Text from periodical advertisements was transcribed directly from  scans into an Excel file with two sheets (Advertisement_Metadata.csv and Advertisement_Items.csv) entry by entry. One example of each unique advertisement was recorded per year of publication. The same approach to spelling errors and item classification used for catalogue data was applied to periodical advertisement data.

Metadata fields in Catalogue_Items.csv and Advertisement_Items.csv use the same controlled vocabularies to enable cross-dataset analysis. A fuller account of the data processing process is located in Data_Essay.md.

3\. Instrument- or software-specific information needed to interpret the data:

No specialized software, packages, or scripts are required to use the datasets.

4\. Standards and calibration information, if appropriate:

Not applicable.

5\. Environmental/experimental conditions:

Not applicable. Data was derived from historical primary sources held in research library collections.

6\. Describe any quality-assurance procedures performed on the data:

All transcriptions from sales catalogues were hand checked against original scans twice. Items listed for sale were cross-referenced against entries in Peter Mendes's bibliography _Clandestine Erotic Fiction in English, 1800–1930 (1993)_ and Henry Spencer Ashbee's three bibliographies (_Index Librorum Prohibitorum_, 1877; _Centuria Librorum Absconditorum_, 1879; and _Catena Librorum Tacendorum_, 1885). Uncertain classifications are flagged with question marks or notes in the relevant fields.

The same cross-referencing against Mendes and Ashbee was applied to data derived from periodical advertisements. Uncertain classifications are flagged with question marks or notes in the 'notes' field.

After creation, all metadata entries were checked for consistency and typos and corrections were made as needed. A second round of consistency checking was undertaken in February 2026 prior to submission of a final version of the files for publication.

7\. People involved with sample collection, processing, analysis and/or submission:
\Sarah Bull (Toronto Metropolitan University) — sole researcher responsible for collection, transcription, processing, classification, and submission.

**DATA-SPECIFIC INFORMATION**

**1\. Catalogue_Metadata.csv** is a flat-file with each row describing a catalogue. There are 18 rows of data and 12 columns.

The columns are:

**Catalogue_ID:** Text (identifier). The unique ID number assigned to the catalogue.

**Catalogue_Type:** Text (controlled vocabulary). Indicates whether the catalogue was a "standalone" catalogue or published or bound in another publication.

**Year:** Text. The year in which the catalogue was published. Most dates are estimates. One is confirmed.

**Title:** Text. The title of the catalogue.

**Publisher:** Text. The person who issued the catalogue.

**Place**: Text. The address listed in or otherwise associated with the catalogue.

**Languages:** Text (controlled vocabulary). The languages used in the catalogue. Most catalogues are written solely in English. However, some catalogues describe French titles in French.

**Item_Location:** Text. Provides information on present location of the physical catalogue, including the institution, collection, and call number.

**Marginalia:** Boolean (yes/no). Indicates whether the catalogue contains marginalia.

**Marginalia_Description:** Text (blank if no marginalia). If the catalogue contains marginalia, it is described in this field.

**Pages:** Integer. The number of pages in the physical catalogue.

**Notes:** Text Any additional notes about the physical catalogue.

**2\. Catalogue_Items.csv** is a flat-file with each row describing one item listed for sale in one of the catalogues. There are 1660 rows of data and 25 columns.

The columns are:

**Catalogue_ID**: Text (identifier). The unique ID number assigned to the catalogue in which the item is listed for sale.

**Base_ID**: Text (identifier). The unique ID number for the catalogue entry in which the item is listed for sale.

**Item_ID**: Text (identifier). The unique ID number for the item listed for sale in the catalogue. In most cases, the Base_ID and Item_ID are identical. However, in cases in which multiple items are mentioned in a single catalogue entry (e.g. a print that was sold coloured for one price and uncoloured for a different price), the Base_ID and the Item_ID are distinct. I have included both in the file as distinguishing between catalogue entries and items listed for sale may be useful for some analyses.

**Page**: Integer. The page of the catalogue in which the item is listed for sale.

**Item_Number**: Text. The number assigned to the item in the catalogue. In cases where catalogue items are unnumbered, I assigned a number in square brackets (e.g. \[32\]). In a handful of cases, items are assigned erroneous or duplicate numbers in the catalogues, or are not numbered in catalogues that assigned numbers to most items. In these cases, I indicate numbering discrepancies (e.g. \[duplicate_number]\, \[unnumbered_item]\, or 132 \[102]\)  

**Short_Title**: Text (controlled vocabulary). The short title assigned to the item. This field enables users to view all listings for the same title in cases in which an item was advertised under variant titles. I did not aim for edition-level specificity: different editions of the same title are listed under the same short title. The corresponding field in Advertisement_Items.csv uses the same short titles for titles that appear in both datasets.

**Title_Printed**: Text. The title or name of the item, as it was printed in the catalogue.

**Subtitle_Printed**: Text. The subtitle of the item, as it was written in the catalogue. Blanks indicate that no subtitle was provided.

**Attribution**: Text. The author or editor to whom the catalogue attributes the item. Blanks indicate no attribution.

**Item_Type:** Text (controlled vocabulary). Categorizes the item by physical type (e.g. book, condom, stereoscopic slide). "Book" is used for both books and pamphlets. The corresponding field in Advertisement_Items.csv uses the same controlled vocabulary.

**Genre:** Text (controlled vocabulary). Categorizes the item by genre. The corresponding field in Advertisement_Items.csv uses the same controlled vocabulary.

**Catalogue_Description**: Text (blanks indicate no description). The description of the item as it was printed in the catalogue.

**Illustrations**: Boolean (yes/no). Indicates whether the item contains illustrations, or is a visually oriented item (e.g. a print or an illustrated object).

**Price_Printed**: Text. The price of the item as it was printed in the catalogue. The same field appears in Advertisement_Items.csv.

**Price_Pounds**, **Price_Shillings**, **and Price_Pence**: Integer. Together, these fields express the original price of the item in pounds, shillings, and pence. The same fields appear in Advertisement_Items.csv.

**Total_Price_Pence**: Integer. The total price of the item in pence. Entries in this field are derived from values in the Price_Pounds, Price_Shillings, and Price_Pence columns. This field is included because expressing prices in pence makes it easier to analyze pricing in pre-decimal British currency. The same field appears in Advertisement_Items.csv.

**Postage_Printed**: Text (blanks indicate no information). The charge indicated for postal delivery of the item, as it was printed in the catalogue. The same field appears in Advertisement_Items.csv.

**Postage_Pence**: Integer. Postal delivery charges are expressed in pence in this field to facilitate some forms of analysis. Blanks indicate that no information was provided about postage costs. The same field appears in Advertisement_Items.csv.

**Languages**: Text (controlled vocabulary). Indicates whether a book was advertised as written in French or in English. For non-book items (e.g. prints, condoms), the language is labelled Not_Applicable.

**Translation**: Text. Indicates whether the catalogue reports that the item was a translation and, if provided, the reported original language in which the item was translated from.

**In_Mendes:** Boolean (yes/no). Indicates whether the item is mentioned in Peter Mendes, _Clandestine Erotic Fiction in English 1800-1930: A Bibliographical Study_ (1993; repr. Routledge, 2016). The same field appears in Advertisement_Items.csv.

**In_Ashbee:** Text (controlled vocabulary). Indicates whether the item is mentioned in Pisanus Fraxi \[Henry Spencer Ashbee\], _Index Librorum Prohibitorum_ (1877); _Centuria Librorum Absconditorum_ (1879); or _Catena Librorum Tacendorum_ (1885). The same field appears in Advertisement_Items.csv

**Notes**: Text. Additional notes on the item. In cases in which marginalia appears alongside an item, a description of the marginalia is included in this field.

**3\. Catalogue_Dating_and_Attribution.md** is a text document with 16 entries. The entries document how I dated and attributed the catalogues. Different copies of the same catalogue are grouped into one entry.

- **4\. Advertisement_Metadata.csv** is a flat-file with each row describing a periodical advertisement. There are 581 rows of data and 9 columns.

The columns are:

**Ad_ID:** Text (identifier). The unique ID assigned to the periodical advertisement.

**Year:** Integer. The year the advertisement was issued.

**Seller_Real_Name:** Text. The birth name or "real identity" of the agent who placed the advertisement. Where the real identity of the agent is unknown, it is designated Unknown. Where the real identity of the agent is uncertain, this is indicated with a question mark following the name.

**Identity_Note:** Text. Notes on the identity of the seller, including references to sources used for identification. This variable makes the Notes variable more managable by separating notes on seller identity from notes on other aspects of advertisements. Blanks indicate no information about identity.

**Seller_ID:** Text (controlled vocabulary). A name assigned to all advertisements known to have been placed by the same agent. This field is necessary because in some cases the "real identity" of the person who placed the advertisement is unknown or uncertain, and because sellers frequently used variant names in periodical advertisements.

**Seller_Name_Printed:** Text. The name of the agent who placed the advertisement as printed in the advertisement. This may be a name, initials, a company name, or some combination.

**Address:** Text. The agent's address, as it was printed in the advertisement.

**Location:** Text. The bibliographical citation for the advertisement. This indicates exactly where and when the advertisement was published and enables dataset users to find the original advertisement.

**Notes**: Text. Any notes about the advertisement.

- **5\. Advertisement_Items.csv** is a flat-file with each row describing one item listed for sale in one of the periodical advertisements. There are 5084 rows of data and 16 columns.

The columns are:

**Ad_ID:** Text (identifier). The unique ID assigned to the periodical advertisement.

**Item_ID:** Text (identifier). The unique ID for the item listed in the advertisement.

**Short_Title:** Text (controlled vocabulary). The short title assigned to the item. This field enables users to see all listings for the same title even in cases where they were advertised under variant titles. I did not aim for edition-level specificity: different editions of the same title are listed under the same short title. The corresponding field in Catalogue_Items.csv uses the same short titles for titles that appear in both datasets.

**Title_Printed:** Text. The title or name of the item, as it was written in the advertisement. I have transcribed any further details about the item provided in the advertisement here. Very abbreviated titles are common in periodical advertisements.

**Item_Type:** Text (controlled vocabulary). Categorizes the item by physical type (e.g. book, condom, stereoscopic slide). "Book" is used for both books and pamphlets. The corresponding field in Catalogue_Items.csv uses the same controlled vocabulary.

**Genre:** Text (controlled vocabulary). Categorizes the item by genre. The corresponding field in Catalogue_Items.csv uses the same controlled vocabulary.

**Price_Printed:** Text. The price of the item, as printed in the advertisement. The same field appears in Catalogue_Items.csv. If a price does not appear in the advertisement, if it is illegible, or if it is listed in foreign currency, this is indicated with a note (e.g. no_price_listed, price_illegible, or price_in_francs)

**Price_Pounds**, **Price_Shillings**, **and Price_Pence**: Integer. Together, these fields express the original price of the item in pounds, shillings, and pence. The same fields appear in Catalogue_Items.csv. Prices for items listed in foreign currency do not have entries in these fields.

**Total_Price_Pence**: Integer. The total price of the item in pence. Entries in this field are derived from values in the Price_Pounds, Price_Shillings, and Price_Pence columns. This field is included because expressing prices in pence makes it easier to analyze prices in pre-decimal British currency. The same field appears in Catalogue_Items.csv. Prices for items listed in foreign currency do not have an entry in this field.

**Postage_Printed:** Text. The charge indicated for postal delivery of the item. Blanks indicate that no information is provided about postage costs. The same field appears in Catalogue_Items.csv.

**Postage_Pence:** Integer (blanks indicate no information). Postal delivery fees are expressed in pence here to enable easier calculations. Blanks indicate that no information was provided about postage costs. The same field appears in Catalogue_Items.csv.

**In_Mendes:** Boolean (yes/no). Indicates whether the item is mentioned in Peter Mendes, _Clandestine Erotic Fiction in English 1800-1930: A Bibliographical Study_ (1993; repr. Routledge, 2016). The same field appears in Catalogue_Items.csv.

**In_Ashbee:** Text (controlled vocabulary). Indicates whether the item is mentioned in Pisanus Fraxi \[Henry Spencer Ashbee\], _Index Librorum Prohibitorum_ (1877); _Centuria Librorum Absconditorum_ (1879); or _Catena Librorum Tacendorum_ (1885). The same field appears in Catalogue_Items.csv.

**Notes:** Text. Any additional notes concerning the item entry.
