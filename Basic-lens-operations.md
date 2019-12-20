Why would you choosing the lens abstraction?

The answer is that it's to enable you to apply divide and conquer to your architecture. By using immutable classes to communicate with different parts, you can ensure that different parts of the system can't accidentally cause data changes. When dealing with immutable classes, there is research and work already done in order to answer the questions around working with immutable data.

In order to find out about the research and theoretical work around lenses you can check out [Bartosz Milewski](https://bartoszmilewski.com/category/lens/) that mentions how to get further. These parts are for those wanting to understand it deeply and is not needed in order to make basic use of the abstraction.

The basic operations to work with simple lenses (in the library called DataLens in reference to [Haskell 98 implementation of lenses](https://hackage.haskell.org/package/data-lens)) are the following: