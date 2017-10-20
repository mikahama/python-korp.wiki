# Specifying Korp url

Before making any queries, you have to define which Korp to use. By default, the library knows kielipankki, språkbanken and GT. These can be passed as string to the costructor

    from korp.korp import Korp
    korppi = Korp(service_name="GT")

In case there's another provider with their own Korp, you can also pass the url to the Korp API.

    from korp.korp import Korp
    korppi = Korp(url="http://www.yourkorp.com/korp.cgi")

# Listing corpora

All queries require you to specify which corpora you want to use. The library lets you query for all available corpora easily.

    corpora = korppi.list_corpora()

You can also limit the corpora to the ones starting with a specific string

    corpora = korppi.list_corpora("SME")

To get more information about the corpora in the system, you can use the following code, where corpora is a list of corpora you want to learn more about

    corpora = korppi.corpus_information(corpora)

# Queries

## Concordance

To get concordances for a query, run

    query = '[pos="A"] "go" [pos="N"]'
    number, concordances = korppi.concordance(query, corpora)

Optionally, you can specify _start_ and _end_ indices. **Note: This code will only return the first 1000 results**. The _number_ variable indicates the total number of results. To get **all** results, run

    query = '[pos="A"] "go" [pos="N"]'
    number, concordances = korppi.all_concordances(query, corpora)

