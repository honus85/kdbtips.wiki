Kdb is a database written in the k language. Created by Artur Whitney with origins from APL. It is affiliated with Kx systems and a subsidiary of First Derivatives. https://code.kx.com/q/

Kx K language is in its fourth generation hence the language is known as k4. However there now exists k up to k9 generation

q is the language built on top of k which provides more human/sql like syntax

What makes kdb so fast is due to the nature of its column based data arrangement, that means column based operations do not need to load a full row into cache, but rather just loads the column that is required for calculation, making it extremely efficient. In memory it is also vector based. 
We can similarly envisage for on disk data, a block of column data on a disk, means all the data is next to each other, rather than spread out in different blocks, meaning the actuator arm does not need to travel as far.

This then also allows for more efficient serialisation of data because each column has the same type and hence you can enumerate the data far easier than a row, which containts multityped data.

There is a common misconception that kdb is just a database. It is quite the opposite of a traditional database where sql is portrayed as a component of the database, however in the world of k, k came first then the database was a product of the language. 

The Kx Systems webpage consists of very clear and detailed documentation, and they have purchased q for mortal which couple up being a very effective learning resource https://code.kx.com 