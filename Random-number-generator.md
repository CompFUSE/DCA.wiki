Monte Carlo integration relies on drawing random numbers. In the quantum Monte Carlo solvers of DCA++, we provide each walker with its own random number generator (RNG). There are different options for the type of the RNG. DCA++ features a [wrapper class](https://github.com/eth-cscs/DCA/wiki/Random-number-generator#wrapper-for-random-number-library-of-c11) for the [random number library of C++11](http://en.cppreference.com/w/cpp/numeric/random). Using the CMake variable <tt>DCA_RNG</tt> one can choose the underlying <tt>std</tt> random number engine:

	std::ranlux48_base (default)
	std::ranlux48
	std::mt19937_64

Alternatively, any other RNG that satisfies the specified [interface](https://github.com/eth-cscs/DCA/wiki/Random-number-generator#interface) can be plugged into DCA++. This is done by selecting the <tt>custom</tt> option of <tt>DCA_RNG</tt> and providing the class name (including namespaces) and the header file of the RNG, and the library, if required:

	$ cmake ../dca_source \
		-DDCA_RNG=custom \
		-DDCA_RNG_CLASS=mynamespace::MyRng \
		-DDCA_RNG_HEADER=/path/to/my_rng.hpp \
		-DDCA_RNG_LIBRARY=/path/to/my_rng.a \
		...

## Interface

### Contructor

	RandomNumberGenerator(const int proc_id, const int num_procs, const uint64_t seed = 0);
	
<tt>proc_id</tt>: (MPI) process ID  
<tt>num_procs</tt>: total number of (MPI) processes

### Seeding

In order to sample uncorrelated configurations in the Markov Chain Monte Carlo procedure, it is important that the RNG of each walker is uniquely seeded. For this purpose, we provide the following utility functions declared in the header [random_utils.hpp](https://github.com/eth-cscs/DCA/blob/master/include/dca/math/random/random_utils.hpp), that we recommend to use in the constructor of the RNG (see [std_random_wrapper.hpp](https://github.com/eth-cscs/DCA/blob/master/include/dca/math/random/std_random_wrapper.hpp)).

<tt>getGlobalId</tt> computes a **unique** global ID from the <tt>local_id</tt> (= ID within the process) and the <tt>process_id</tt>, where <tt>num_procs</tt> is the total number of processes:

	int getGlobalId(const int local_id, const int process_id, const int num_procs);
		
<tt>generateSeed</tt> computes a **unique** seed from the unique <tt>global_rng_id</tt>, where the parameter <tt>offset</tt> can be used to generate different seeds:

	uint64_t generateSeed(const int global_rng_id, const uint64_t offset = 0);
	

### operator()

	double operator()();
	
Generates the next random number in the interval [0,1).

### Non-copyable, but movable
To prevent undesired correlations, RNGs should be non-copyable. However, to store them in an STL-container like <tt>std::vector</tt>, they have to be move-constructible. For example, a <tt>std::vector</tt> containing <tt>num_rngs</tt> RNGs is easily and efficiently created by using <tt>emplace_back</tt>:

	std::vector<RandomNumberGenerator> rngs;
	for (int i = 0; i < num_rngs; ++i)
    	rngs.emplace_back(proc_id, num_procs, seed);



## Wrapper for random number library of C++11
Defined in header [<tt>std_random_wrapper.hpp</tt>](https://github.com/eth-cscs/DCA/blob/master/include/dca/math/random/std_random_wrapper.hpp).  
The wrapper class for the [random number library of C++11](http://en.cppreference.com/w/cpp/numeric/random) is templated on the type of the random number engine:
	
	template <typename Engine>
	class StdRandomWrapper;
	
For example, a RNG that uses the *64-bit Mersenne Twister* algorithm is constructed by:

	StdRandomWrapper<std::mt19937_64> rng(proc_id, num_procs, seed);