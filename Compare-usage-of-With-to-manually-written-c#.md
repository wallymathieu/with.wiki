#### Sample classes

```c#
public class Sale
{
    public Sale(int id, Customer customer, IEnumerable<Product> products, DateTime timeOfSale)
    {
        this.Id = id;
        this.Customer = customer;
        this.Products = products;
        this.TimeOfSale = timeOfSale;
    }
    public int Id { get; }
    public Customer Customer { get; }
    public IEnumerable<Product> Products { get; }
    public DateTime TimeOfSale { get; }

    public static readonly DataLens<Sale, Customer> CustomerLens =
        LensBuilder<Sale>.Of(m => m.Customer).Build();
}

public class Customer
{
    public Customer(int id, string name, IEnumerable<string> preferences=null, string email=null, string phone=null)
    {
        this.Id = id;
        this.Name = name;
        this.Preferences = preferences;
        this.Email = email;
        this.Phone = phone;
    }
    public int Id { get; }
    public string Name { get; }
    public IEnumerable<string> Preferences { get; }
    public string Email { get; }
    public string Phone { get; }
    public static readonly DataLens<Customer,string> NameLens =
        LensBuilder<Customer>.Of(m => m.Name).Build();
    public static readonly DataLens<Customer,IEnumerable<string>> PreferencesLens =
        LensBuilder<Customer>.Of(m => m.Preferences).Build();
}
```

Setting the name of the customer of a sale would then be:
```
var nextInstance = Customer.NameLens.Compose(Sale.CustomerLens).Set(oldInstance, newName);
```

#### Using pure c# without libraries

The basic operations needed to work with immutable data is get and set, so we need setter equivalents implemented as shown below:

```c#
public class Customer
{
    public Customer(int id, string name, IEnumerable<string> preferences, string email, string phone)
    {
        this.Id = id;
        this.Name = name;
        this.Preferences = preferences;
        this.Email = email;
        this.Phone = phone;
    }
    public int Id { get; }
    public string Name { get; }
    public IEnumerable<string> Preferences { get; }
    public string Email { get; }
    public string Phone { get; }

    public Customer SetId(int v)
    {
        return new Customer(v, Name, Preferences, Email, Phone);
    }
    public Customer SetName(string v)
    {
        return new Customer(Id, v, Preferences, Email, Phone);
    }
    public Customer SetPreferences(IEnumerable<string> v)
    {
        return new Customer(Id, Name, v, Email, Phone);
    }

    // another approach if you do not use nulls would be:
    public With(int? id=null, string name=null, IEnumerable<string> preferences=null, string email=null, string phone=null)
    {
        return new Customer(id??Id, name??Name, preferences??Preferences, email??Email, phone??Phone);
    }
}
```

Setting the name of the customer of a sale would then be:

```c#
var nextInstance = oldInstance.With(customer: oldInstance.Customer.With(name: newName));
```

For a more deeply nested structure you would get something like:

```c#
var nextA=a.With(
  b : a.B.With(
    c : a.B.C.With(
      d : a.B.C.D.With(
        e : a.B.C.D.E + 1
))));
```

What would be in mutable code:

```c#
a.B.C.D.E += 1;
```

and with lenses could be expressed as:

```c#
var lens = D.ELens.Compose(C.DLens).Compose(B.CLens).Compose(A.BLens);
var nextA= lens.Set(oldInstance, lens.Get(oldInstance)+1);
```