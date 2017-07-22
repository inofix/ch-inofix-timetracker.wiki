# Configuration

If you operate Inofix' timetracker with result-sets with more than 10.000 records, make sure, that your elasticsearch configuration has an appropriate result window size. The result window size can be configured via the `index.max_result_window` property in `$ELASTIC_SEARCH_HOME/config/elasticsearch.yml` .

A minimalistic `elasticsearch.yml` will have the following settings: 

    cluster.name: LiferayElasticSearchCluster
    
    index.max_result_window: 20000


