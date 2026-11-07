# What is Variant Matching?

Variant matching is a processing step in the compiler pipeline that collects all variants and constructors and produces two tables; one that matches constructors to the variant they are a part of, and one that matches a variant to all of its constructors. These tables are being produced to assist with typechecking, and so we can easily catch when pattern matching on variants is incomplete.

# Implementation details

All of the information we need will be contained in VariantDecl AST nodes. Within this node, we have the variant and all of it's constructors, so we simply have to create a function that arranges the data how we want, and then we can fold that function over a program. 

# What are the types of the tables?

There are many options for how to represent these tables. What follows is a list of what datastructures were considered, and why they were/were not chosen.

Since there are two tables that serve two separate functions, the first question is whether they should be returned separately or together. Since both tables can be constructed at the same time, it is sensible for them to be returned by a single function, which would necessitate them being packaged together. Some readability may be lost by returning two distinct pieces of data in a single package, but this can be compensated for with choice of datastructure.

Then, how should the data be packaged? The two most sensible options are a tuple, and an object.

* **Tuple.** The tuple has the advantage of simplicity. You can write `variant_table, constructor_table = generate_variant_table decl_list` and you're good to go. The disadvantage would be less clarity when using the `generate_variant_table` function, as you would have to know which table is returned in which position, this is a minor downside however. It could be argued that a record type would address this downside, but in my opinion it only shifts the burden from know positions, to knowing names.

* **Object.** Using an object allows for the largest amount of abstraction from the user. With the data stored internally, an object would only need to expose methods that lookup either a constructor or variant and return the relevant data. With this, the user doesn't need to know anything how the table is represented, they only need to know the names of the lookup methods. The downsides are the complexity, and the imperative nature of objects clashing with the functional design of the project. Compared to tuples, objects are significantly more complex, meaning they are inherently more difficult to maintain. Additionally, students are less likely to have experience with OCaml objects, adding another layer of complexity. Ultimately, the benefits of using an object can be achieved by returning a tuple of functions, so objects are likely not the best option.

This leaves the question of how the tables themselves are represented. The ADT clearly need to be a Map, as we are relating keys and values. The three best datastructures for this are [map](https://ocaml.org/docs/maps), [hashtable](ocaml.org/docs/hash-tables), and the humble association list. 

* **Map. vs hashtable.** Maps and hashtables are very similar in OCaml. The major difference is that maps are functional with an O(log(n)) lookup, and hashtables are built imperatively with an average O(1) lookup. The way that hastables are imperative is that items are added to them by side effect. This looks like `Hashtbl.add my_hash "key" "value";`. While it's fairly easy to understand what this is doing, it does add the notion of state to the compiler, which I believe should be avoided when possible. 

* **Association List.** We also have the option to forgo built in modules and implement a map ourselves. Maintaining a list of pairs, with the first element as our key, and the second element as our value, offers a dead simple option to get the behavior we want. The advantage of this is keeping all of the logic internal to pirouette. Collaborators wouldn't need to reference OCaml docs, and could figure out exactly what the code is doing purely by inspection. The disadvantage would be having the worst runtime (O(n) lookup), and requiring a more involved implementation. As mentioned above, runtime shouldn't be a huge concern for us, and we can always refactor if it does become an issue. As for the additional implementation, the only additional function needed would be a lookup function. Not only would this be simple to implement, we need to write a function like this anyway, since we're returning a tuple of lookup functions.

With all of this in consideration. I think the best option is to return a tuple of functions. The first function will take the name of a variant as a string, and return a optional list of strings, those strings being the names of that variant's constructors. The second function will take a constructor as a name, and return the name of the variant it's a constructor of as an optional string. Internally, these functions will be looking up these names in an association list that the variant matching function will build. 

For reference, these association lists will have an O(n) lookup time. They would be a good candidate for optimization if typechecking is too slow.