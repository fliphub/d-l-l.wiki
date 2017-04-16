Although it's rare to need to bundle dependencies on node (in the majority of use cases, they're excluded by using [webpack-node-externals](https://www.npmjs.com/package/webpack-node-externals)) it can be done. 


By default, dll references don't get properly required on node. To solve this, `.nodeEntry` assembles the require statements alongside your entry with ease. 


[see the node exec example](https://github.com/fliphub/d-l-l/tree/master/example/node)
