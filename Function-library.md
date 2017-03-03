The need of a suitable data structure for efficient storage and easy manipulation of objects like Hamiltonians, Green's functions, or self-energies led to the development of DCA++'s [function library](https://github.com/eth-cscs/dca_ethz/tree/master/include/dca/function). Its applicability, however, goes beyond the mentioned physical quantities, as the library allows to work with any *function* defined on a physical space or an arbitray indexable domain. The main component is the [<tt>function</tt>](https://github.com/eth-cscs/dca_ethz/wiki/Function-library#dcafuncfunction) class, that, like a mathematical function, assigns a value/object of the target space to each element of its [domain](https://github.com/eth-cscs/dca_ethz/wiki/Function-library#domains).  
The purpose of this page is to give a basic introduction to the function library and provide the knowledge that is required to post process the [output of a DCA++ calculation](https://github.com/eth-cscs/dca_ethz/wiki/Output-(HDF5)). For more examples we refer to the function library's [unit tests](https://github.com/eth-cscs/dca_ethz/tree/master/test/unit/function).

Elements of the function library (except for the [physics domains](https://github.com/eth-cscs/dca_ethz/wiki/Function-library#physics-domains)) are declared in the namespace <tt>dca::func</tt>.

## Domains

**TODO**: Explain need/usage of <tt>dmn_0</tt>.

Domains are classes that represent the discrete or discretized space, on which functions are defined.  
Domains are **types** (not objects), meaning all member functions are static.  
To be used within the function library, domain classes are required to satisfy the following basic **interface**:

	// Returns the name of the domain.
	static const std::string& get_name();
	
	// Returns the size of the domain.
	static std::size_t get_size();

	// Returns the elements of the domain.
	// At the moment, other components of the function library require this method to return a non-const reference.
	static /*const*/ std::vector<ElementType>& get_elements();

In addition, some domains provide a <tt>write</tt> method to write out the domain's name and its elements.

	template <typename Writer>
	static void write(Writer& writer);

**Example:** [Imaginary time domain](https://github.com/eth-cscs/dca_ethz/blob/master/include/dca/phys/domains/time_and_frequency/time_domain.hpp)

### Physics domains

[Physics domains](https://github.com/eth-cscs/dca_ethz/tree/master/include/dca/phys/domains) contain various predefined domain classes. On the one hand, they implement real and momentum space grids (e.g. the DCA cluster), and discrete or discretized physical spaces (e.g. Matsubara freqency or imaginary time). On the other hand, they are built for a number of enumerable objects (e.g. electron spin, DCA iteration), which allows to define functions on them.
The code provides the following (physics) domains, that are declared in the namespace <tt>dca::phys::domains</tt>:

| Class name | Physical space |
|------------|-------------|
| [time_domain](https://github.com/eth-cscs/dca_ethz/blob/master/include/dca/phys/domains/time_and_frequency/time_domain.hpp) | Imaginary time domain [-&beta;,&beta;] |
| TBC | ... |


### <tt>dca::func::dmn</tt>

Defined in header [<tt>dmn.hpp</tt>](https://github.com/eth-cscs/dca_ethz/blob/master/include/dca/function/domains/dmn.hpp):

	template <int size, class element_t = int>
	class dmn;

The class allows to create custom domains, that can be used with the function class. Size and element type can be chosen via template arguments and a static member function is provided to set the elements.
	
**Example:**

	using TwoElementDmn = dca::func::dmn<2, int>;
	std::vector<int> elements{42, 99};
	TwoElementDmn::set_elements(elements);

### <tt>dca::func::dmn_variadic</tt>

Defined in header [<tt>dmn_variadic.hpp</tt>](https://github.com/eth-cscs/dca_ethz/blob/master/include/dca/function/domains/dmn_variadic.hpp):

	template <typename... domain_list>
	class dmn_variadic : public domain;

The class builds the cartesian product domain of an arbitrary number of subdomains. It allows to create functions that depend on multiple variables.

**Example:**  
The cluster self-energy in DCA has two band and two spin indices, and is a function of cluster momentum and fermionic Matsubara frequency:

	using ClusterSelfEnergyDomain = dca::func::dmn_variadic<BandDmn, SpinDmn, BandDmn, SpinDmn, KClusterDmn, FreqDmn>;


## <tt>dca::func::function</tt>

**TODO:** Extend.

Defined in header [<tt>function.hpp</tt>](https://github.com/eth-cscs/dca_ethz/blob/master/include/dca/function/function.hpp):
	
	template <typename scalartype, class domain>
	class function;

For each element of its <tt>domain</tt> the class stores an object of type <tt>scalartype</tt>.  
The <tt>operator()</tt> allows read and write access.

**Examples:**
	
	// Simple example
	using MyDomain = dca::func::dmn<3, int>;
	dca::func::function<double, MyDomain> f;  // Initialized with zeros.
	f(0) = 3.14;
	f(1) = 2. * f(0);

	// Function to store the cluster self-energy
	dca::func::function<std::complex<double>, ClusterSelfEnergyDomain> cluster_self_energy;
	