
Today March 31st, 2022 I compared speed of `mini_racer` and Node.js.

# Platform

I couldn't compare on adJ 7.1a1 because libv8 has compilation issues with the recent clang of that platform.

Then I used a Laptop with:

* Processor: Intel(R) Core(TM) i5-8265U 8 cores.
* RAM: 8GB
* Operating System: Ubuntu 21.10
* Node.js: 16.14.0 installed with nvm
* Ruby: 3.0.0 installed with rvm with gemsets in user space


# Preparation of the `mini_racer` benchmark

I cloned the master branch of mini_racer and run
bundle
rake
It produce the error:
```
cp tmp/x86_64-linux/mini_racer_extension/3.0.0/mini_racer_extension.so tmp/x86_64-linux/stage/lib/mini_racer_extension.so
/home/vtamara/comp/ruby/mini_racer/lib/mini_racer.rb:6:in `<top (required)>': undefined method `require_paths' for nil:NilClass (NoMethodError)
```

But I was able to install the gem (I guess precompiled) with:
```
% gem install mini_racer
Fetching mini_racer-0.6.2.gem
Building native extensions. This could take a while...
Successfully installed mini_racer-0.6.2
```

To run the babel benchmark I did
```
cd mini_racer/bechmark/babel
```
And in the Gemfile changed the line:
```
gem 'mini_racer', path: '../../'
```
bye removign `, path: '../../'` so the benchmark will use the installed gem.

I run benchmark with `mini_racer`:
```
% bundle exec ruby bench.rb 
```

And then with `Node.js` 
```
% node bench_node.js 
```

To run the uglify benchmark I did analogus steps in the directory `benchmark/exec_js_uglify`


# Results of babel benchmark

```
% bundle exec ruby bench.rb 
107.638547 load babel
mini racer 245.63389999999998 transform
mini racer 136.00871 transform
mini racer 107.751951 transform
mini racer 91.45205200000001 transform
mini racer 92.916148 transform
mini racer 78.54188099999999 transform
mini racer 84.429853 transform
mini racer 76.42903199999999 transform
mini racer 89.70468500000001 transform
mini racer 72.84783999999999 transform
mini racer 10x 716.3434669999999 transform
mini racer 10x 672.19839 transform
mini racer 10x 656.803133 transform
mini racer 10x 644.338204 transform
mini racer 10x 669.813773 transform
mini racer 10x 632.5552 transform
mini racer 10x 637.2754170000001 transform
mini racer 10x 616.257543 transform
mini racer 10x 621.600582 transform
mini racer 10x 626.336146 transform
```

----

```
% node bench_node.js 
Running V8 version 9.4.146.24-node.20
91 requiring babel
190 transpile
114 transpile
93 transpile
79 transpile
77 transpile
70 transpile
73 transpile
67 transpile
69 transpile
67 transpile
658 transpile 10 times
642 transpile 10 times
621 transpile 10 times
619 transpile 10 times
630 transpile 10 times
594 transpile 10 times
611 transpile 10 times
574 transpile 10 times
590 transpile 10 times
576 transpile 10 times
```

Cleaning and comparing this results, `mini_racer` in all the cases is slower than Node.js.  In its fastest case it is 2.6% slower and its slowest case it is 19.5% slower with an average of 10% slower.


# Results of uglify benchmark

```
exec_js_uglify master % bundle exec ruby bench.rb node
Benching with node
node minify discourse_app.js 11000.563412ms
node minify discourse_app_minified.js 9899.891416999999ms
node minify discourse_app.js twice (2 threads) 13247.968232ms

exec_js_uglify master % bundle exec ruby bench.rb mini_racer
Benching with mini_racer
mini_racer minify discourse_app.js 13102.9107ms
mini_racer minify discourse_app_minified.js 12039.30939ms
mini_racer minify discourse_app.js twice (2 threads) 16506.145027ms
```

Here `mini_racer` was between 19,1% slower and 24,5% slower with an average of 21.7%.


# Conclusion

For short javascript tasks `mini_racer` is 10% slower than Node.js, for longer tasks `mini_racer` is 21.7% slower than Node.js.