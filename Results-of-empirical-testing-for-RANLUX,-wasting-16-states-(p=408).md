Scalar ranlux skipping (asm version): wasting 16 states (p=408)

```sh
time ./ranlux_test 9 >(~/rpmbuild/BUILD/practrand-0.95/PractRand-RNG_test stdin32 -tlmax 32T -multithreaded) | tee ranlux-PractRand.log

PractRand-RNG_test using PractRand version 0.95
RNG = RNG_stdin32, seed = unknown
test set = core, folding = standard (32 bit)

rng=RNG_stdin32, seed=unknown
length= 512 megabytes (2^29 bytes), time= 2.5 seconds
  no anomalies in 161 test result(s)

rng=RNG_stdin32, seed=unknown
length= 1 gigabyte (2^30 bytes), time= 5.8 seconds
  no anomalies in 172 test result(s)

rng=RNG_stdin32, seed=unknown
length= 2 gigabytes (2^31 bytes), time= 11.3 seconds
  Test Name                         Raw       Processed     Evaluation
  [Low1/32]DC6-9x1Bytes-1           R=  +6.3  p =  2.1e-3   unusual          
  ...and 182 test result(s) without anomalies

rng=RNG_stdin32, seed=unknown
length= 4 gigabytes (2^32 bytes), time= 21.8 seconds
  no anomalies in 193 test result(s)

rng=RNG_stdin32, seed=unknown
length= 8 gigabytes (2^33 bytes), time= 46.1 seconds
  no anomalies in 203 test result(s)

rng=RNG_stdin32, seed=unknown
length= 16 gigabytes (2^34 bytes), time= 94.1 seconds
  no anomalies in 213 test result(s)

rng=RNG_stdin32, seed=unknown
length= 32 gigabytes (2^35 bytes), time= 189 seconds
  no anomalies in 222 test result(s)

rng=RNG_stdin32, seed=unknown
length= 64 gigabytes (2^36 bytes), time= 378 seconds
  no anomalies in 231 test result(s)

rng=RNG_stdin32, seed=unknown
length= 128 gigabytes (2^37 bytes), time= 752 seconds
  no anomalies in 240 test result(s)

rng=RNG_stdin32, seed=unknown
length= 256 gigabytes (2^38 bytes), time= 1499 seconds
  no anomalies in 249 test result(s)

rng=RNG_stdin32, seed=unknown
length= 512 gigabytes (2^39 bytes), time= 2992 seconds
  no anomalies in 257 test result(s)

rng=RNG_stdin32, seed=unknown
length= 1 terabyte (2^40 bytes), time= 5983 seconds
  no anomalies in 265 test result(s)

rng=RNG_stdin32, seed=unknown
length= 2 terabytes (2^41 bytes), time= 11948 seconds
  no anomalies in 272 test result(s)

rng=RNG_stdin32, seed=unknown
length= 4 terabytes (2^42 bytes), time= 23891 seconds
  no anomalies in 279 test result(s)

rng=RNG_stdin32, seed=unknown
length= 8 terabytes (2^43 bytes), time= 47756 seconds
  no anomalies in 286 test result(s)

rng=RNG_stdin32, seed=unknown
length= 16 terabytes (2^44 bytes), time= 95521 seconds
  no anomalies in 292 test result(s)

rng=RNG_stdin32, seed=unknown
length= 32 terabytes (2^45 bytes), time= 190900 seconds
  no anomalies in 298 test result(s)

Scalar ranlux skipping (asm version): wasting 16 states (p=408)
  
real    3181m41.264s
user    1756m38.898s
sys     116m14.196s 
```