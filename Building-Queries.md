
As stated in introduction, queryable builder is made to simplify querying your datasource using query objects. Based on queryObject properties and their attributes, builder can filter, sort and paginate through your **IQueyryable**.

To query your datasource, builder uses the combination of predefined _**attributes**_, **operators** and **conventions**.

## Non-nested Queries

Queryable builder allows for querying both properties defined on the returning type as well as querying it's navigation properties. In this section we will cover building non-nested queries. 

Further in text, whenever there is a `source` variable, it is of type `IQueryable<Product>` where `Product` is the following type:

```cs
public class Product 
{
    public decimal Price { get; set; }
    public string Name { get; set; }
}
```

### Nullable properties

In most scenarios, you will want to use nullable types as your query object properties. When the property has the value of `null`, the builder simply ignores that property - it's not included in the predicate.

Consider the following scenario:

```cs
public class ProductQuery
{
    [QueryProperty]
    public decimal? Price { get; set; }
}
```

```cs
    var queryObject = new ProductQuery { Price = null };
    var result = source.BuildQuery(queryObject);
```

The result are going to be IQueryable<Product> with no predicate built - queryable with all the products will be returned. However, if we set the price property to some value, only products who'se price **_matches_** the value will be returned:

```cs
    var queryObject = new ProductQuery { Price = 250 };
    var result = source.BuildQuery(queryObject);
```
The query resulted with all the product having the price set exactly to 250.

### Operators
There is a set of operators, exposed as enum for you to state the resulting predicate operation. They are all part of the `ComparisonOperator` enum:

```cs
public enum ComparisonOperator
{
    MoreThan,
    MoreThanOrEqualsTo,
    LessThan,
    LessThanOrEqualsTo,
    Equals,
    Contains,
    StartsWith,
    EndsWith,
    NotEqual
}
```

Each operator tells the builder how to _treat_ the **_incomming property value_** against the actual datasource property. By default, if no operator is stated, _**Equals**_ is used. When the queryObject property is not null, operator is going to dictate the underlying predicate.

```cs
public class ProductQuery
{
    [QueryProperty(ComparisonOperator.Contains)]
    public string Name { get; set; }
}
```

```cs
   var queryObject = new ProductQuery { Name = "test" };
```
Using the query object above, the resulting query will contain all the products containing "test" in their name, regardless of the text-case.   

