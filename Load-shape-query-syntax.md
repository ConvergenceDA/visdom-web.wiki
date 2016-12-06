## Shape Query Endpoint

The `/shape/query` end point supports interactive filtering of residential customers as cluster members of load shape clusters. First, customers are filtered using standard filter criteria. Then the load shape membership information (cluster member counts and total kwh) for that subset of customers is computed. The top N shapes can then be identified using either membership counts or total energy. These are then returned as a dataset with N rows of sorted cluster centers and columns 1:24 as the hourly values for the cluster center load shapes and columns 25-26 as the total khw per cluster and total membership count per clister.

You can retrieve the data by calling `/query/shape?/s/<source>/<sort_type>/<topN>/f/<usual filter criteria>`. Where sort type is `members` or `kwh` and `topN` is the number of shapes to return (a subset from the total set of 1000).

For example, 

1. [↪](http://localhost:8080/query/shape?/s/basics/members/25/f/kw.mean|>4) `/query/shape?/s/basics/members/25/f/kw.mean|>4` retrieves the top 25 shapes for households with kw.mean > 4, sorted by membership counts
2. [↪](http://localhost:8080/query/shape?/s/basics/kwh/9) `/query/shape?/s/basics/kwh/9` retrieves the top 9 shapes for all customers by kwh totals
