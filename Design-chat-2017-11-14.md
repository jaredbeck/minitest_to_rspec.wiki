# now

```
/lib
  /minitest_to_rspec
    /expression_builders
``` 
    
# A - basically leave it as is, but add: rspec + minitest

```
/lib
  /minitest_to_rspec
    /rspec
    /minitest
    /model
    /subprocessors
```

# B

```
/lib
  /minitest_to_rspec
    /rspec
      stub.rb # knows how to generate rspec sexp.
    /minitest
      stub.rb # can answer qs like "what is your test title?"
    /input
      processor.rb
      /subprocessors
      /model
        call.rb # can answer qs like "what is your method name?"
```
 
# C

```
/lib
  /minitest_to_rspec
    /rspec
      /expression_builder
        stub.rb
      /model
        stub.rb # example_name
    /minitest
      stub.rb # test_method_name
    /input
      processor.rb
      /subprocessors
      /model
```
    