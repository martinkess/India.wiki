#####Notes on Scraping 
* Lok Sabha 2004 and 2009 have different structures than Lok Sabha 2014.
* Since the Grand Total of 2004 and 2009 do not include insurance policy valuations but 2014 does, I created a new variable called "TOTAL_MOVABLE_ASSETS" to include insurance policies.

######TO DO:
1. Scrape by i) asset type and sub-details. (Important for matching to company data) & ii) ownership
MK: Anne, I think I know how to do it, at least for 2014, for "Bond and Debentures". I tried the following code:
```
def inv_companies(cand_id):
    dict_holdings = {}
    list_persons = ['self','spouse','dependent1','dependent2','dependent3']
    for person in list_persons:
        all_cies = [x for x in massets[cand_id][person][2]]
        try:
            amount = [float(all_cies[i].replace(u'\xa0', u' ').encode('utf-8').replace(',','').rstrip()) for i in range(0,len(all_cies)) if i%4==1]
            names = [all_cies[i].encode('utf-8').title().split('\r')[0] for i in range(0,len(all_cies)) if i%4==0]

            person_holdings = dict(zip(names,amount))
        except ValueError:
            person_holdings = {"mistake!": cand_id}
        dict_holdings.update(person_holdings)
    return dict_holdings
```
2. Analyze asset data by winners and losers

Need to fix location of suplot title:

3. Questions for Giri: 

-on working with imbalanced data
-log transformation of income data + normalization? 
