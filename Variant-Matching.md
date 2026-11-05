# What is Variant Matching?

Variant matching is a processing step in the compiler pipeline that collects all variants and constructors and produces two tables; one that matches constructors to the variant they are a part of, and one that matches a variant to all of its constructors. These tables are being produced to assist with typechecking, and so we can easily catch when pattern matching on variants is incomplete.

# Implementation details

All of the information we need will be contained in VariantDecl AST nodes. Within this node, we have the variant and all of it's constructors, so we simply have to create a function that arranges the data how we want, and then we can fold that function over a program. 

# What are the types of the tables?

There are many options for how to represent these tables. What follows is a list of what datastructures were considered, and why they were/were not chosen.

Since there are two tables that serve two separate functions, the first question is whether they should be returned separately or together. Since both tables can be constructed at the same time, it is sensible for them to be returned by a single function, which would necessitate them being packaged together. Some readability may be lost by returning two distinct pieces of data in a single package, but this can be compensated for with choice of datastructure.

Then, how should the data be packaged? The two most sensible options are a tuple, and an object.
The tuple has the advantage of simplicity. You can write `variant_table, constructor_table = generate_variant_table decl_list` and you're good to go. The disadvantage would be less clarity when using the `generate_variant_table` function, as you would have to know which table is returned in which position, this is a minor downside however. It could be argued that a record type would address this downside, but in my opinion it only shifts the burden from know positions, to knowing names.

Using an object allows for the largest amount of abstraction from the user. With the data stored internally, an object would only need to expose methods that lookup either a constructor or variant and return the relevant data. With this, the user doesn't need to know anything how the table is represented, they only need to know the names of the lookup methods. The downsides are the complexity, and the imperative nature of objects clashing with the functional design of the project. Compared to tuples, objects are significantly more complex, meaning they are inherently more difficult to maintain. Additionally, students are less likely to have experience with OCaml objects, adding another layer of complexity. Ultimately, the benefits of using an object can be achieved by returning a tuple of functions, so objects are likely not the best option.

This leaves the question of how the tables themselves are represented,

*Talk about Maps, Hashtables, Association Lists, 
