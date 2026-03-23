### Resources:
- numeric_std vs std_logic_arith (bad)
  - https://www.doulos.com/knowhow/vhdl/vhdl-vector-arithmetic-using-numeric_std/
  - https://community.altera.com/discussions/fpga-device/numeric-std-vs-std-logic-arith-packages/67183
  - https://nandland.com/vhdl-math-std_logic_arith-vs-numeric_std/

### FUNCTIONS
- [LOG2()](https://stackoverflow.com/questions/12750007/vhdl-use-the-length-of-an-integer-generic-to-determine-number-of-select-lines)
  ```
  use IEEE.math_real."ceil";
  use IEEE.math_real."log2";
  result := integer(ceil(log2(real(a))));
  ```
- [EXT()](https://www.csee.umbc.edu/portal/help/VHDL/packages/std_logic_arith_syn.vhd):
  ```
  record_b.longer_field <= EXT( record_a.shorter_field(C_ID_QUAD_RANGE) ,  record_b.longer_field'length );
  ```
- conv_integer()
 
### CONCANTENATION:
[reference](https://forums.xilinx.com/t5/Design-Methodologies-and/VHDL-others-for-highest-part-of-the-vector/td-p/814140)

Single-assignment:
```
din <=              (26x"0"  , flt_out(37 downto 32)) ; -- vhdl 2008
din <=      x"000000" & "00" & flt_out(37 downto 32)  ; 
din <= (31 downto  6 => '0') & flt_out(37 downto 32)  ;
din <= ( 1     to 26 => '0') & flt_out(37 downto 32)  ;
din <=               26x"0"  & flt_out(37 downto 32)  ; -- 2008
```
Multi-assignment:
```
din(31 downto 6) <= (others => '0');
din(5 downto 0)  <= flt_out( ... );
```
### [ATTRIBUTES](https://www.csee.umbc.edu/portal/help/VHDL/attribute.html)
```
 The syntax: **ENTITY** followed by an **APOSTROPHE** and one of the following **ATTRIBUTE NAME**.
 Generally: 
 T - represents any type. 
 A - represents any array or constrained array type.
 S - represents any signal.
 E - represents a named entity.

T'BASE       is the base type of the type T
T'LEFT       is the leftmost value of type T. (Largest if downto)
T'RIGHT      is the rightmost value of type T. (Smallest if downto)
T'HIGH       is the highest value of type T.
T'LOW        is the lowest value of type T.
T'ASCENDING  is boolean true if range of T defined with to .
T'IMAGE(X)   is a string representation of X that is of type T.
T'VALUE(X)   is a value of type T converted from the string X.
T'POS(X)     is the integer position of X in the discrete type T.
T'VAL(X)     is the value of discrete type T at integer position X.
T'SUCC(X)    is the value of discrete type T that is the successor of X.
T'PRED(X)    is the value of discrete type T that is the predecessor of X.
T'LEFTOF(X)  is the value of discrete type T that is left of X.
T'RIGHTOF(X) is the value of discrete type T that is right of X.
A'LEFT       is the leftmost subscript of array A or constrained array type.
A'LEFT(N)    is the leftmost subscript of dimension N of array A.
A'RIGHT      is the rightmost subscript of array A or constrained array type.
A'RIGHT(N)   is the rightmost subscript of dimension N of array A.
A'HIGH       is the highest subscript of array A or constrained array type.
A'HIGH(N)    is the highest subscript of dimension N of array A.
A'LOW        is the lowest subscript of array A or constrained array type.
A'LOW(N)     is the lowest subscript of dimension N of array A.
A'RANGE      is the range  A'LEFT to A'RIGHT  or  A'LEFT downto A'RIGHT .
A'RANGE(N)   is the range of dimension N of A.
A'REVERSE_RANGE  is the range of A with to and downto reversed.
A'REVERSE_RANGE(N)  is the REVERSE_RANGE of dimension N of array A.
A'LENGTH     is the integer value of the number of elements in array A.
A'LENGTH(N)  is the number of elements of dimension N of array A.
A'ASCENDING  is boolean true if range of A defined with to .
A'ASCENDING(N)  is boolean true if dimension N of array A defined with to .
S'DELAYED(t) is the signal value of S at time now - t .
S'STABLE     is true if no event is occurring on signal S.
S'STABLE(t)  is true if no even has occurred on signal S for t units of time.
S'QUIET      is true if signal S is quiet. (no event this simulation cycle)
S'QUIET(t)   is true if signal S has been quiet for t units of time.
S'TRANSACTION  is a bit signal, the inverse of previous value each cycle S is active.
S'EVENT      is true if signal S has had an event this simulation cycle.
S'ACTIVE     is true if signal S is active during current simulation cycle.
S'LAST_EVENT is the time since the last event on signal S.
S'LAST_ACTIVE  is the time since signal S was last active.
S'LAST_VALUE is the previous value of signal S.
S'DRIVING    is false only if the current driver of S is a null transaction.
S'DRIVING_VALUE  is the current driving value of signal S.
E'SIMPLE_NAME  is a string containing the name of entity E.
E'INSTANCE_NAME  is a string containing the design hierarchy including E.
E'PATH_NAME  is a string containing the design hierarchy of E to design root.
```

### [VHDL Vector Arithmetic using Numeric_std:](https://www.doulos.com/knowhow/vhdl/vhdl-vector-arithmetic-using-numeric_std/)
![](https://github.com/alex-aleyan/vhdl/blob/main/images/numeric_std_conversions.gif)
![](https://github.com/alex-aleyan/vhdl/blob/main/images/numeric_std_summary.gif)

### VHDL Predefined Types from the package standard 
- https://www.csee.umbc.edu/portal/help/VHDL/types.html



## All:


### CHAPTER 1

Types of quantities:
1. integer
1. bit
1. bit-vectors

Flow:
1. Design Entry:
    1. System Specification, architecture and code implementation.
1. Simulations: Timing diagrams
1. Synthesis Optimization - Determines how exactly the circuit will be realized in a specific hardware: 
	1. Net-list, log and schematics.
	1. Component and interconnection Delay

Popular Synthesis tools: 
1. Synplify Pro by Synopsys.
1. Quartus II by Alter.
1. Vivado by XILINX
1. Leonardo spectrum by Mentro graphics.

**Netlist**:  A textual representation of circuit schematic in terms of a number of components, identifying each component and nets that are connecting the components. 
  	
**RTL**:  A level of description of a digital circuit in which operation if spread over several clock cycles describes circuit behavior as a ﬂow of data between registers. 
  
**Simulation:**  A process of functional veriﬁcation of the circuit using a model of the circuit without an actual hardware in place under the given set of stimuli/conditions (test data), and the output is timing waveforms. 

SUMMARY: 
- CAD tools are design automation tools used for designing of complex circuits. 
- Use of CAD tools depends on the level of circuit to be designed. 
- HDLs are important EDA tools that are used for circuit design even when circuit schematic is not known and only functionality of the circuit to be designed is known. 
- Any EDA tool has three steps to follow: DESIGN ENTRY, SIMULATION AND SYNTHESIS. 
- Simulation is used for functional and timing veriﬁcation, while synthesis is used for circuit and timing analysis, based on the family of components used. 
- Any HDL should essentially have the capability to describe circuit functionality and the ability to abstract the true behavior of a circuit. 
    - VHDL and Verilog are the two most popularly used HDLs. 
    - VHDL stands for Very High Speed Integrated Circuit (VHSIC) Hardware Description Language.

### CHAPTER 2: CLASSES AND TYPES:

#### FEATURES OF VHDL:
VHDL is a powerful design language with ability to model digital systems at different levels of abstraction varying from gates to complex digital systems.  
Features of VHDL are listed as follows:
	
1. VHDL is a hardware description language used for design entry and simulation of digital circuits.
1. VHDL is an event-driven language; that is, whenever an event occurs on signals in VHDL it triggers the execution of the statement. (event refers to the change in value).
1. VHDL is technology platform-independent language and portable by allowing different vendors to use same design descriptions across different target technologies for implementation, even though it offers ﬂexibility to work with speciﬁc technology too.
1. VHDL allows both concurrent as well as sequential modelling which are effective in capturing the features of real-life complex circuits consisting both concurrent COMBINATIONAL logic as well as synchronous SEQUENTIAL logic.
1. It gives user the ﬂexibility to deﬁne the data-types that are speciﬁc to user needs apart from the predeﬁned types.
1. It strongly supports code reusability and code sharing by including features of packages, user-deﬁned libraries and subprograms.
1. It includes advance features of conﬁguration allowing multiple architectures that are existent for the same design.	
1. VHDL supports ﬂexible design methodologies: top-down approach, in which the system is designed at a higher level and then reﬁned to its schematic using simulation and synthesis; bottom-up approach in which the design is started at its gate level and the smaller modules are brought together and simulated to verify its functional behavior as a system; or mixed approach  which uses both top-down as well as bottom-up approach.
1. It is a CASE-INSENSITIVE language, that is, it does not differentiate between lowercase and upper-case letters. Internally, a compiler converts all characters to uppercase.
1. VHDL is also said to be strongly typed language, that is, it does not support implicit conversion between data types. Thus, conversion functions are used to convert from one type to another.
1. It allows general purpose designs with the help of generics and attributes.
1. It allows design veriﬁcation at three levels: compilation (syntax check) and simulation, synthesis, and post-synthesis simulation.

####  BASIC TERMINOLOGIES OF VHDL:

- **ENTITY**: Entity is referred to the circuit which is to be modelled. Every entity is deﬁned by a unique name and encodes hardware abstraction of the actual hardware device. It represents the external interface of the circuit that is to be designed. An entity with one external view can have more than one internal view (functionality description). Since VHDL allows a hierarchical design, one entity when used in the description of another higher level entity is referred to as a component.
- **ARCHITECTURE**: All entities to be designed in VHDL have an architecture description. The architecture describes the functionality of the entity. A single entity can have multiple architectures. Single entity can have multiple architectures in a single file or two different files with their own same-named entity and different architectural implementation.	
- **COFIGURATION**: In case of entity with multiple architectures, a conﬁguration is used to bind an entity to a particular architecture for simulation or bind a component instance to an entity — architecture pair.
- **SUBPROGRAMS**: Subprograms are user-deﬁned pieces of code that are written to perform speciﬁc functions and can be stored and reused when needed. The VHDL supports two types of subprograms—FUNCTIONS and PROCEDURES.
- **PACKAGE** (Similar to Header Files in C): A package is a collection of commonly used data types and subprograms that are used in a design allowing it to be reused by being included in the design in a similar way as header ﬁles are included in C/C++.
- **LIBRARY**: To create a design in VHDL the ﬁrst step is to include libraries that are needed in design. A VHDL library is nothing but a collection of all in-built deﬁned language constructs like predeﬁned data types, conversion functions, language features and so on. Library stores all this information in the form of packages consisting of functions, type deﬁnitions and procedures.  The VHDL being an IEEE standard has a predeﬁned library IEEE which contains packages such as STD_LOGIC_1164, STD_LOGIC_ARITH, STD_LOGIC_UNSIGNED, and STD_LOGIC_SIGNED; and library STD containing package standard. All user-defined packages and programs are by default stored in library called WORK.

- A true hardware abstraction in a VHDL requires a VHDL entity and a VHDL architecture as follows:
    - The **ENTITY** deﬁnes an external interface. It defines how the outside world sees it by specifying the number of pins available and whether the pins are input or outputs. Think of it as specifying the physical appearance of an IC chip, the number of pins the chip is to have and whether the pins are input or outputs of the chip.
    - The **ARCHITECTURE** deﬁnes internal functionality. The "guts" of the module; the circuitry inside the chip the user doesn’t see with his eyes, but can find shown as a schematic in the chip’s datasheet.
    
SIGNAL some_name_of_signal : TYPE := some_initial_value;   --inside the ARCHITECTURE section of your code  \
	```SIGNAL counter : integer range MIN_COINT to MAX_COUNT:=0;```

CONSTANT some_name_of_constant 		: TYPE 		:= some_initial_value;   --inside the ARCHITECTURE section of your code  \
	```CONSTANT MAX_VALUE : natural := 5;```

VARIABLE some_name_of_variable 		: TYPE 		:= some_initial_value;   --inside the PROCESS of an ARCHITECTURE section \
	```VARIABLE counter : integer range MIN_COUNT to MAX_COUNT:=0;```



MODE : is one of the reserved words to indicate the PORT direction and can be one of the next keywords:
- **IN** - unidirectional port, indicating that the signal is an input and data can be written to from the outside world of the component.
- **OUT** - unidirectional port, indicating that the signal is an output of the entity whose value can only be read.
- **BUFFER** - bidirectional port, indicating that the signal is an output of the entity whose value can be read inside the entity’s architecture
- **INOUT** - bidirectional port, indicating that the signal can be an input or an output.

TYPE:   a built-in or user-deﬁned signal type. Examples of types are **BIT, BIT_VECTOR, BOOLEAN, CHARACTER, STD_LOGIC, AND STD_ULOGIC**.
- **BIT** - can have the values 0 and 1
- **BIT_VECTOR** - is a vector of bit values (e.g., bit_vector (0–7))
- **STD_LOGIC, STD_ULOGIC, STD_LOGIC_VECTOR, STD_ULOGIC_VECTOR** (**std_ulogic** and **std_logic** are preferred over the **bit** and **bit_vector types**).

Value Types  (not used for ports; generics, signals, or variables only):
- **BOOLEAN** - can take on TRUE and FALSE values only.
- **INTEGER** - can have a range of integer values.
    - **NATURAL** - ranges from 0 to INTEGER'HIGH
    - **POSITIVE** - ranges from 1 to INTEGER'HIGH
- **REAL** - can have a range of real values (floating point decimal from -1.0E38 to +1.0E38).
- **CHAR** - any printing character.
- **TIME** - to indicate time.

Flip Flop Example:
```
entity ff is
generic (
    DATA_WIDTH : natural := 32;
);
port (	
    CLOCK       : in  std_logic; 
    DATA_IN   : in  std_logic_vector(DATA_WIDTH-1 downto 0);
    DATA_OUT  : out std_logic_vector(DATA_WIDTH-1 downto 0);
);
end ff ;

architecture ff_arch of ff is
    
    signal   data      : std_logic_vector(DATA_WIDTH-1 downto 0);  
    
begin

   FF_P : process(CLOCK)
       if (rising_edge(CLOCK)) then
           data     <= DATA_IN;
           DATA_OUT <= data;
       end if;
   end process;
   
end ff;
```

Counter Example:
```
entity counter is
generic (
    MAX_COUNT  : natural := 0; 
    MIN_COUNT  : natural := 7;
    DATA_WIDTH : natural := 32;
);
port (	
    CLOCK      : in  std_logic; 
    RESET      : in  std_logic;
    COUNT_OUT  : out std_logic_vector(DATA_WIDTH-1 downto 0);
);
end counter ;

architecture sreset_counter_arch of counter is
    
    constant MAX_VALUE : natural := 5;     
    signal   count     : std_logic_vector(DATA_WIDTH-1 downto 0);  
    
begin

    COUNTER_P : process(CLOCK)
        if (rising_edge(CLOCK)) then
            count <= count + 1;
            if (RESET = '1') then -- synchronous reset
                count <= (others=>'0');
            end if;
        end if;
    end process;

end sreset_counter_arch;


architecture areset_counter_arch of counter is
    
    constant MAX_VALUE : natural := 5;     
    signal   count     : std_logic_vector(DATA_WIDTH-1 downto 0);  
    
begin

    COUNTER_P : process(CLOCK, RESET)
        
        if (RESET = '1') then -- asynchronous reset
            count <= (others=>'0');
        elsif (rising_edge(CLOCK)) then
            count <= count + 1;
        end if;
    end process;

    COUNT_OUT <= data;
   
end areset_counter_arch;
```

Instantiating inside a top file example:
```
entity top is 
    generic (
        PL_LINK_CAP_MAX_LINK_WIDTH  : integer := 4
    );
    port (
        CLOCK_IN;
        RESET_IN
    );

end;

architecture toparch of top is

    signal   count     : std_logic_vector(DATA_WIDTH-1 downto 0);  

    component counter is
    generic (
        MAX_COUNT  : natural := 0; 
        MIN_COUNT  : natural := 7;
        DATA_WIDTH : natural := 32;
    );
    port (	
        CLOCK      : in  std_logic; 
        RESET      : in  std_logic;
        COUNT_OUT  : out std_logic_vector(DATA_WIDTH-1 downto 0);
    );
    end component counter ;
 
begin

    -- component mapping
    COUNTER_I: entity work.counter(sreset_counter_arch)
    generic map (
        MAX_COUNT  => 0, 
        MIN_COUNT  => 7,
        DATA_WIDTH => 32;
    )
    port(
        CLOCK      => CLOCK_IN,
        RESET      => RESET_IN,
        COUNT_OUT  => count
    );

end architecture toparch;
```

### CHAPTER 3:

```

OBJECTS:

DEFERRED CONSTANTS: A constant can be declared inside Entity Declaration, Architecture Declaration, or inside a Process-Declarative part.

	ENTITY entity_name IS
	GENERIC(generics declared here);
	PORT(ports declared here);
 	--We could declared and initialized data objects here (CONSTANTS or SIGNAL, but not VARIABLE)
	END entity_name;

	ARCHITECTURE arch_name OF entity_name IS
 	--We could declared and initialized data objects here (CONSTANTS or SIGNAL, but not VARIABLE)
	BEGIN
	P1:PROCESS(sensitivity list of ports)
	        --We could declared and initialized data objects here CONSTANTS, SIGNAL, or VARIABLE!!!!)
		BEGIN
			Sequential Statements
		END PROCESS P1;
	
	END arch_name;


Every object has:

	CLASS name_identifier: DATA_TYPE := optional_initial_value

	- Unique NAME-IDENTIFIER: whatever name user feels like giving to a variable, constant or signal...
	- a CLASS: Determines the nature of the data it holds.
		
		There are 3 types of data CLASSES:
		
		- CONSTANT: 
			* Template: CONSTANT name_of_constant: TYPE := initial_value;
-- Notice the assignment operator := is used.
				Ex: CONSTANT rise_time: TIME:= 5ns;
			* Can be declared and initialized later (deferred constants; not recommended)
* Can be declared inside ENTITY, ARCHITECTURE (between ARCHITECTYRE and BEGIN) or PROCESS DECLARATIVE part (between PROCESS and BEGIN)
				    		
		- VARIABLE: Used for local storage to hold a single value
			* Template: VARIABLE name_of_variable: TYPE:= initial_value; Notice the assignment operator := used
			* Allowed within sequential constructs only!!!! (inside a subprogram or inside a process)
			* To be declared after the keyword PROCESS (between process_name:PROCESS(sens. list) and BEGIN)
			* Its value is updated immediately without a delay (which is important is sequential programming.)
		
		- SIGNAL: Used to model interconnections/nodes and can hold a list of values
			* Template: SIGNAL name_of_signal: TYPE [:= initial_value]
			* A SIGNAL can be initialized to a value.
* Can be declared inside an ENTITY declaration, ARCHITECTURE body (declarative part), or inside PACKAGE declaration.
			* Can be used anywhere inside ENTITY or ARCHITECTURE
			* By default, all port objects are type SIGNAL
	
	- DATA TYPE: VERY IMPORTANT CONCEPT!

* Data TYPES cannot be mixed meaning (no !implicit! conversion like in C where promotion or demotion of a data type is automatic)
			* Pre-defined types:
			- BIT: simple data type which can be '1' or '0'
				ex:	SIGNAL x: BIT;
				   	VARIABLE z: BIT :='1'; 
				    	CONSTANT a: BIT:='1';
			- BIT VECTOR: an array of two-level (synonym of binary; can take on 1 or 0 value) bit logic
				ex:	SIGNAL x: BIT_VECTOR(7 DOWNTO 0); 	--  MSB_ _ _LSB
				    	SIGNAL y: BIT_VECTOR(0 TO 7); 	--  LSB_ _ _MSB
- STD_ULOGIC: Unresolved 9-value data type meaning if there are conflicting logical levels at the driver of any signal, the conflict is not auto-resolved.
				ex: SIGNAL x: STD_ULOGIC_VECTOR(7 DOWNTO 0); 	--  MSB_ _ _LSB

				######################################The output wires should not be connected directly.
					‘X’	Forcing unknown
					‘0’	Forcing low
					‘1’	Forcing high
					‘Z’	High impedance (tri-state buffer)
					‘W’	Weak unknown
					‘L’	Weak low
					‘H’	Weak high
					‘-’	Don’t care
					‘U’	Unresolved
			- STD_LOGIC (subtype of std_ulogic): Is an 8-value subtype of std_ulogic which does not include 'U' logic level.
Multiple driver signals are allowed!
Arithmetic operation are allowed (while BIT ones do not allow such operation)!
Use Library Packs: IEEE.STD_LOGIC_ARITH.ALL / IEEE.STD_LOGIC_UNSIGNED.ALL / IEEE.STD_LOGIC_SIGNED.ALL

ex:	SIGNAL x: STD_LOGIC; 
SIGNAL x: STD_LOGIC_VECTOR(7 DOWNTO 0); 	--  MSB_ _ _LSB
 
					Table 3.2 Resolution Table for STD_LOGIC
					  	X	0	1	Z 	W	L 	H	–
					X 	X 	X 	X 	X 	X 	X 	X	–
					0 	X	0 	X	0	0	0	0 	X
					1 	X 	X	1	1	1	1	1 	X
					Z 	X	0	1	Z 	W	L 	H 	X
			 		W 	X	0	1 	W 	W 	W 	W	X
					L 	X	0	1	L	W	L	W 	X
					H 	X	0	1 	H 	W 	W 	H 	X
					– 	– 	X	X 	X 	X 	X 	X	X
Note: The std_logic and std_ulogic types can be used instead of bit type, but vice versa may not always be true. A big advantage of using std_logic instead of bit type is resolution in case of multiple drivers. Apart from this, use of don’t-care logic level is of particular importance in practical digital circuits which is not included in binary logic-based bit type. But note that “don’t care” cannot be used as  “_ _ 11_ _” as simulation does not recognize don’t-care logic. So instead, std_match function has to be used to use don’t care.  ???

			- INTEGER: Ranges from -2^31 to 2^31 (part of the package standard of STD library)
All arithmetic and relational operators are allowed with integers
				  - NATURAL: subsystem of INTEGER ranges from 0 to 2^31
				  - POSITIVE: subsystem of INTEGER ranges from 1 to 2^31
				  
				  Ex: 	SIGNAL x: STD_LOGIC_VECTOR (N-1 downto 0);
				      	VARIABLE a: NATURAL;
				    	CONSTANT b: POSITIVE := 3;
				      
			- REAL: Floating-point types in VHDL ranges from -1.0E38 to 1.0E38
				- All arithmetic and relational operators are allowed with integers
				- Exponential notation can be used: 31.3 E -2 	(which is 31.3*(10^-2) )

				Ex: 	SIGNAL signal_name REAL; -- ":=" can be used to initialize it?

			- CHAR: Single ASCII characters are represented in VHDL predefined-type CHAR.
- Represents a single character enclosed in single quotes ' ' or a string of characters included in double quotes " " just like in C!
				Ex: 	SIGNAL x: CHAR := 'a';
					CONSTANT x: CHAR := "Hellow World";
			- TIME: Used to represent simulation time and delays.
				- NON SYNTHESIZABLE, but useful for simulations!!!
				- Can be written as: 32 s, 5 ns and so on.
				- Can take Positive or Negative values.
				- Predefined time type DELAY_LENGTH is used for Non-Negative values!
				- Arithmetic operations applied with some restrictions: 
				- Addition, subtraction, identity and negation operators can be applied.
					*Dividing or multiplying TIME value  by an INTEGER value results in TIME value
					*Dividing two TIME values can result in INTEGER.
				-Supported TIME units: pS, nS, uS, mS, SEC, MIN, HR.

				Ex: SIGNAL clk : TIME := 20 ns;
		
			- User defined types: Using TYPE keyword, user can introduce his own data type.

				TYPE type_name IS type_definition;
				SIGNAL x: type_name;

					Ex:
					--Define a type:
					TYPE my_bit_type IS BIT;
					--Declare a signal of the previously defined type:
					SIGNAL x: my_bit_type;

				RANGE: Allows the user to define a value over a scalar range:
- Integer Type: Predefined type ranging from -2^31 to 2^31 (32-bit value with 1 sign bit). However, using keyword RANGE, an integer type over a required range of values can be created:

					Ex: TYPE my_variable_type IS RANGE -32 to 32

					- Real Type: A range of floating point values can also be created as follows:

					Ex: TYPE float_range IS RANGE -5.1 TO 10.3;

SUBTYPE of a user defined type: Using SUBTYPE keyword, a subtype of a user defined type can be declared as follows:

					Ex:	TYPE my_range IS RANGE 31 DOWNTO 0;
				  		SUBTYPE my_range_subtype IS my_range RANGE 7 DOWNTO 0;

TYPE real_range IS RANGE -5.1 TO 10.3;
SUBTYPE float_range_subtype IS real_range RANGE 0.0 to 1.8;

				ENUMERATOR TYPE: Just like in C, enumerator type uses a list of values a signal can take!

					TYPE enum_value IS (list)
					Ex:    	TYPE color IS (Red, Blue, Green);
					    	TYPE binary IS (0,1);
				
					- Especially useful for State-Machines:
	
					Ex:	TYPE state IS (idle, start, state_1, state_2);
						VARIABLE x: state; -- thus x can take only on the values listed above.

PHYSICAL TYPE: Used to represent physical quantities by adding keyword UNITS and END UNITS: current, voltage and so on
					Ex: 	TYPE voltage IS RANGE 0 TO 440;
						UNITS 
							V
							mV = (1/1000) V;
							uV = (1/1000) mV;
						END UNITS;

				ARRAY: 
					- Arrays work just like in C, and the syntax is next:

						Ex: TYPE reg IS ARRAY (0 TO 7) OF BIT; 
					
						-- Also, SUBTYPE can be used as follows:
	
						Ex:TYPE reg IS ARRAY (0 TO 7) OF std_logic_vector(31 downto 0);
						     SUBTYPE positive IS INTEGER RANGE 1 TO INTEGER'HIGH; 
     -- where HIGH is the highest value supported by the type (which is 7).

- Unconstrained arrays are useful when declaring a general type to be used to declare subtypes with defined size:
				
						Ex: TYPE array_type IS ARRAY (INTEGER RANGE <>) OF INTEGER;
						      SUBTYPE ten_val IS pos_val (1 TO 10);

RECORD: Very similar to STRUCTURES in C. Used group object of different type together sequentially in a memory block!
			
					Ex: TYPE rec_name IS RECORD
N1: TYPE; 
--Is this supposed to be BIT, or INTEGER instead of TYPE keyword like: N1: INTEGER := 5;
						N2: TYPE;
					    END RECORD;
						-- To access a member of a structure use:
					    rec_name.N1 <= 5;

				ACCESS: Similar to POINTERS in C: 
	
					TYPE ptr_name IS ACCESS: type_it_points_to  
- where IS ACCESS tells it’s a pointer and type_it_points_to tells the size of memeroy it points to - and how this memory is organized.
					- Only a class VARIABLE can be of ACCESS type.
					- Must point to a value stored in dynamically allocated memory block.
					- To allocate memory block, use keyword Ptr = NEW.
					- Allocated variable is initialized to a value NULL by default!
					- Pointer is a type INTEGER by default?!
					- To free the memory block, use DEALLOCATE(Ptr).
- Since only a class VARIABLE can be used with pointers, ACCESS type is limited to sequential PROCESS modeling as a result!
		
					Scalar Object:
					Ex: TYPE ptr1 IS ACCESS: INTEGER;
					      VARIABLE r1: ptr1;
					      r1 := NEW INTEGER(3); -- initialized to 3
				 
					Array Object:
					Ex: TYPE arr_ex IS ARRAY(0 TO 9) OF INTEGER;
					      TYPE ptr1 IS ACCESS: arr_ex;
	
					      VARIABLE r1: ptr1;
					      r1.all := NEW arr_ex(0,1,2,3,4,5,6,7,8); -- initialization or each array member
					    -- to acces an individual array member:
					    r1.all(3) := NEW arr_ex(2);

					Record Object:
					ex: TYPE rec1 IS RECORD
						ROLL_No: INTEGER;
						MARKS: REAL;
						GRADE: CHAR;
					    END RECORD;

					    TYPE ptr1 IS ACCESS: rec1;
						VARIALE r1: ptr1;
						r1 := NEW rec1(2260, 67.5, 'C');
						-- to access:
						r1.ROLL_No := 2213;

INCOMPLETE TYPE: Types which are not specified completely at the time of declaration. Needed for recursive reference (or self-reference)

					Ex:	TYPE stack; -- will be re-declared again

					    	TYPE stack_ptr IS ACCESS stack; -- a pointer of type stack

					    	TYPE stacks IS RECORD
						input: INTEGER;
						ptr: stack_ptr; -- pointer of type stack_ptr; definitetly looks like a linked list purpose!
					   	END RECORD;
					    
				FILE TYPE: A stream of values of a specific type that can be read or written during simulation.
					
					ex: TYPE identifier IS FILE OF data_type
					
					- data_type can be of any predefined type or user-defined composite type such as array or record
					- Normally used in testbenches only since it's NOT SYNTHESIZABLE!!!

					To declare an object of type file the following syntax is used:
					
					FILE file_name: file-type IS MODE "physical path";
					
						- file_name: user-defined name
						- MODE: two mode allowed which are IN and OUT.
							Use IN mode if the file to be read from.
							Use OUT mode if the file to be written into
						- READ: allows data to be read from file using READ(file_name, data)
						- WRITE: allows to write data to file using WRITE(file_name, data)
						- ENDFILE: returns true if end of file is reached; using ENDFILE(file_name)
					


			NOTE: 
I. 	To represent a number as a specific base use: BASE#NUMBER#Exponent
				  ex: 2#101101#, 16#F#, 16#A#E2 (which is A*(16^2).
II. 	VHDL does not support implicit data conversion. Therefore it should be converted explicitly using provided functions:

					----------------------------------------------------------------------
					Conversion			Function
					----------------------------------------------------------------------
					std_ulogic    to bit			to_bit(expression)
					std_logic_vector  to bit_vector	to_bitvector(expression)
					std_ulogic_vector  to bit_vector	to_bitvector(expression)
					bit  to std_ulogic			to_stduLogic(expression)
					bit_vector   to   std_logic_vector	To_StdLogicVector(expression)
					bit_vector   to   std_ulogic_vector	To_StdUlogicVector(expression)
					std_ulogic to std_logic_vector	To_StdLogicVector(expression)
					std_logic to std_ulogic_vector	To_StdUlogicVector(expression)

				  	
II.a.	The IEEE std_logic_unsigned and the IEEE std_logic_arith packages allow additional conversions such as from an integer to std_logic_vector and vice versa. The syntax of a type conversion is as follows:
  					type_name (expression);
					
In order for the conversion to be legal, the expression must return a type that can be converted into the type type_name. Following are the conditions that must be fulﬁlled for the conversion to be possible:
					* Type conversions between integer types or between similar array types are possible.
* Conversion between array types is possible if they have the same length and if they have identical element types or convertible element types.
 					* ENUMERATED TYPES CANNOT BE CONVERTED!
			-------------------------------------------------------------------------------------------------------------------------------------------------------
			Type			Range of values
			-------------------------------------------------------------------------------------------------------------------------------------------------------
			bit	 		‘0’, ‘1’
			bit_vector		an array with each element of type bit
			boolean			FALSE, TRUE
			character			any legal ASCI

			file_open_kind*		read_mode, write_mode, append_mode
			file_open_status*		open_ok, status_error, name_error, mode_error
			integer			range is implementation dependent but includes at least – (231 – 1) to  +(231 – 1)
			natural			integer starting with 0 up to the maximum speciﬁ ed in the implementation
			positive			integer starting from 1 up to the maximum speciﬁ ed in the  implementation
			real			Floating-point number in the range of –1.0 × 1038 to +1.0 × 1038  (implementation 							dependent)
			severity_level		note, warning, error, failure
			string			array of which each element is of the type character
time	an integer number of which the range is implementation deﬁned;  units can be expressed in sec, ms, us, ns, ps, fs, min and hr. 
			std_logic			A resolved data type, 8-value system 
			std_ulogic		Unresolved 9-valued logic system
			-------------------------------------------------------------------------------------------------------------------------------------------------------
			






OPERATORS:
  
# Arithmetic operators:
	- Addition, subtraction (+,-):
		- Support addition and multiplication
		- Works for INTEGER and REAL (floating point)
		- Defined for std_logic and std_logic_arith_unsigned types!
	- Concatenation (&):
		- Used to join together 2 or more 1-d ARRAYS or single elements:
			ex: 	"01011" & '1'
			    	"ABC" & "DEF"
			   	'A' & 'B'
	- Multiplication (*):
- Binary operator required both operand to be of same type: INTEGER, REAL, or multiplication of PHYSICAL type with a SCALAR type which equals type PHYSICAL
			ex: c <= a * b;
			      til1 <= 1ns/1ns;
	- Remainder(REM): Returns a remainder of two INTEGER devisions with the sign of first operator:
			ex: 17 REM 4 = 17 - (17/4)*4 = 17 - 4*4 = 1
			      -17 REM 4 = -17 - (-17/4)*4 = -17 + 4*4 = -1
- Modulus (MOD): Also works on INTEGER values and defines as: int1 MOD int2 = int1 – int2 * N where N is the smallest value for which the sign of the result is that of the second operator B:
			ex: 17 MOD 4 = 17 - (17/4) * 1 = 17 - 4* 1= 13

# Logical operators (gates): AND, OR, NOT, NAND, NOR, XOR, EXNOR
	- Defined for BIT, BOOLEAN, STD_LOGIC and STD_ULOGIC and their 1-D vectors.
	- Used to define Boolean logic expression or to perform bit-per-bit operations or arrays of bits
	- Result of the same type as the operand (BIT or BOOLEAN)
	- Operators can be applied to SIGNALS, VARIABLES and CONSTANTS

# Relational operators (Boolean): =, /= (boolean inequality, in C its != ),  <, <=, >, >=
	- Return Boolean true or false.
	- For discrete array types, the comparison is done on an element-per-element basis, starting from the left towards the right.
		Ex: IF a /= b THEN 
			c <= 'C';
	    	END IF;

# Shift-and-rotate operators: 
	- SLL(shift left logic) shifts the bits to left filling the right part with '0'
	- SRL (shift right logic) shifts the bits to right filling the left part with '0'
	- SLA (shift left arithmetic) shifts the bits to left filling the right part with replicated right most bit
	- SRA (shift right arithmetic) shifts the bits to right filling the left part with replicated left most bit
	- ROL (Rotate Left) Rotates bits to the left filling the right part with the bits that leave towards the left
	- ROR (Rotate Right) Rotates bits to the right filling the left part wit hthe bits that leave towrds the right
# Miscellaneous operators:
	- Absolute ( ABS() ) Returns absolute value of a numeric value. Ex: ABS(-2) = 2 
	- Exponential (**) Used as an exponensial, Ex: b <= 3 ** 2;  -- will be equal 9

CHAPTER 4:
BEHAVIOURAL MODELLING (PROCESSES/SEQUENTIAL):

PROCESS STATEMENT: A primary construct used for behavioral modelling. 

- While the sections inside the process are sequential, the statements inside each section of a process are concurrent.
	- It should be kept in mind that:
- Assignments to class VARIABLE are executed immediately and sequentially in each section inside the process, and the values assigned become available during the execution of the process.
- assignments to class SIGNAL are executed concurrently once the END PROCESS statement is reached. However, if a VARIABLE class is also used inside the same section of the process and the variable is assigned a new value prior reaching the line where the value of the variable is assigned to a signal, the SIGNAL will be assigned with the updated value of variable.
- Process can either be in an EXECUTEd or in a SUSPENDed state. The transition from suspended to executed state occurs on event change in any of the sensitivity list signals while transition from execution to suspension state occurs on completion of the process.
		Template:

		Optional_Process_Label:  PROCESS ( Sensitivity List )

-- SIGNAL or VARIABLE declarations; (local to the process) -- declarative region of process 

   		BEGIN 
   			Sequential statements1; 
   			Sequential statement 2; 
  			……………
   			Sequential statement n; 

   		END PROCESS [Process label]; 

POSTPONED PROCESSES: does not get executed till the last possible moment in the simulation cycle.
			-  Typical use of such process is to perform timing check.
			-  The postponed process is the last one to get executed in an entity design.
			-  Waits till all the other non-postponed processes get executed.

		Template:
		POSTOPONED PROCESS (Sensitivity List )
-- SIGNAL or VARIABLE declarations; (local to the process) -- declarative region of process
BEGIN 
   					Sequential statements1; 
   					Sequential statement 2; 
  					……………
   					Sequential statement n; 
   		END PROCESS;

VARIABLES: used for local storage within a process.
	- Allowed only with the sequential style of modelling (within a PROCESS);
	- To be declared in the declarative part of the process (After the sensitivity list and before the BEGIN statement)
	- The scope of the variable is limited to its process!
	- The assignment operator used with instances of class VARIABLE is ":=" (as opposed to "<=" used with instances of class SIGNAL)

##########################################################################################################################################################
#				Signal			#		Variable				
###########################################################################################################################################################    Signals are VHDL data objects used to represent wires and interconnections. 	# Variables represent temporary storage in VHDL.					
#    Assignment operator for signals is ‘<=’.				# Assignment operator for variables is ‘:=’ .			
#    Values of signals are updated only after default delta delay or speciﬁed user delay.	# Values of variables are updated immediately on execution of variable assignment statement. 
#    Signals require event scheduling and synchronizing of signal drivers.		# No event scheduling and synchronizing is  required in case of variables.		
#    Use of signals has greater processing overheads and consumes more memory. 	# Use of variables consumes less memory due to no event scheduling.		
#    Use of signal is allowed with all styles of modelling.			# Use of variables is allowed only with sequential style (inside a process) or subprograms.
##########################################################################################################################################################

SEQUENTIAL STATEMENTS: Follow the sequence of execution
	- Allowed only within the PROCESSes! 
	- IF statement:
		PROCESS (sensitivity list)
	 		BEGIN
			IF condition/event THEN
				Statements(Assignments);
			ELSEIF
				Statements(Assignments);
			END IF;
		END PROCESS

	- CASE statement:
		PROCESS (sensitivity list)
	 		BEGIN
			CASE IS
				 WHEN choice1 => 
					-- Statements(Assignments);
				 WHEN choice2 =>
					-- Statements(Assignments);
				 WHEN OTHERS =>
					Statements(Assignments);
			END CASE;
		END PROCESS;

	- LOOP statement:

		PROCESS (sensitivity list)
	 		BEGIN
				L1:LOOP
					A:=A+1;
					Exit L1 when A > 10;
				END LOOP;
		END PROCESS;

	- FOR LOOP statement:

		* The loop parameter cannot be assigned a value within a loop!
		
		PROCESS (sensitivity list)
	 		BEGIN
				FOR identifier IN range LOOP
					Statements;
				END LOOP;
		END PROCESS;
	
	- WHILE LOOP statement:
		

		PROCESS (sensitivity list)
	 		BEGIN
				WHILE condition LOOP
					Statements;
				END LOOP;
		END PROCESS;

	- EXIT statement: used to jump out of loop conditionally or unconditionally and terminate the loop (Similar to BREAK statement in C).

		PROCESS (sensitivity list)
			BEGIN
				LOOP 
					EXIT or EXIT [LOOP LABEL] or EXIT WHEN condition; 
				END LOOP; 
		END PROCESS;

	- NEXT statement: Used to skip a set of sequential statements or a loop iteration (Similar to CONTINUTE statement in C). 
- When NEXT statement is encountered inside a LOOP, all the statements after NEXT inside the loop are skipped and processing jumps to next iteration, if any.

		PROCESS (sensitivity list)
			BEGIN
				LOOP 
					NEXT  -- or   NEXT WHEN condition  ;  
				END LOOP; 
		END PROCESS;
	
- NULL statement:  used when after a certain condition is met and no action is required to be performed, say, in a CASE statement when for a particular choice no action is to be taken, then NULL statement is used.

		PROCESS (sensitivity list)
	 		BEGIN
				CASE  IS

				 WHEN choice1 => 
					Statements(Assignments);
				 WHEN choice2 =>
				
				 WHEN OTHERS =>
					NULL;
				END CASE;
		END PROCESS;	

WAIT STATEMENTS:  

	Sensitivity List Vs WAIT Statement :   	
- Both sensitivity list as well as WAIT statement can be used to control the execution of a process. 
- Both are mutually exclusive, that is, a process can either have a sensitivity list or any form of a - WAIT statement. 
		- If used together in a process, compiler ﬂags an error. 
- If a process is using WAIT statements for process execution control, it can support multiple WAIT statements in the same process.
- To mimic the behavior of sensitivity list, WAIT statement is generally included at the end of the process, as all the processes are executed at least once during simulator initialization. 
- Sensitivity list being statically allocated has less overhead during simulation against WAIT statement.

	- WAIT ON (change of signals): Used to mimic a sensitivity list as follows:

		PROCESS
	 		BEGIN
			
			WAIT ON (sensitivity list);
		END PROCESS;

 	- WAIT UNTIL Boolean Expression:

		PROCESS
	 		BEGIN
			
			WAIT UNTIL (boolean);
		END PROCESS;

		PROCESS
	 		BEGIN
			WAIT UNTIL CLK’event and CLK = ‘1’; -- same as rising_edge(CLK);

		END PROCESS;


	- WAIT FOR class TIME expression (non-synthesizable) :

		PROCESS
	 		BEGIN
			
			WAIT FOR 15ns;
		END PROCESS;

	- COMBINED FORM:    WAIT ON   signal   UNTIL   Boolean Expression   FOR   time expression  ; 
   		
		Examples: 
   		WAIT ON  A,B;
   		WAIT UNTIL  enable = ‘1’;
   		WAIT FOR  10 ns;
   		WAIT ON  A  UNTIL  enable=’1’  FOR  10 ns ;

ASSERT STATEMENTS: used for exception handling based on self-checking model that reports violations in the design immediately. 
			- Used for exception handling based on self-checking model that reports violations in the design immediately. 
			- ASSERT statement checks the value of a Boolean expression:
				 If true, no action is taken; 
				 If false, a user-speciﬁed message is reported to the user, indicating level of error. 
			- ASSERT statement is a non-synthesizable statement.
			
			PROCESS (sensitivity list)
	 			BEGIN
					ASSERT ( boolean condition )                 --  use of ASSERT statement
                        	 			REPORT “ User provided STRING ” 
                        				SEVERITY ERROR; 
			END PROCESS;


CHAPTER 5:
DATAFLOW MODELLING (CONCURRENT; non-sequential):

The concurrent signal assignment statements are event triggered which implies that any concurrent assignment statement is executed only when any event occurs on the signals that are used in the expression of concurrent signal assignment statement.

CONDITIONAL ASSIGNMENT STATEMENTS:  VHDL allows conditional constructs in dataﬂow modelling analogous to if-else/case in the sequential modelling. Two types of conditional assignment statements are used to check conditions in the dataﬂow style as follows:

	- WHEN-ELSE conditional statement (similar to IF/ELSE):

		ARCHITECTURE mux1 OF mux IS       -- behavioral architecture model of the entity
			BEGIN
   				y <=	a WHEN sel= “00” ELSE
     					b WHEN sel= “01” ELSE
     					c WHEN sel= “10” ELSE
     					d;
			END mux1;


	- WITH-WHEN-ELSE conditional assignment (similar to SWITCH/CASE):

		ARCHITECTURE mux2 OF mux IS     -- behavioural architecture model of the entity
  			BEGIN
  			WITH sel SELECT
     				y <= 	a WHEN “00” ,
       					b WHEN “01” ,
       					c WHEN “10” ,
     					d WHEN OTHERS;
 			END mux2;

BLOCK STATEMENT: Allows partition the program into separate sections with their own signals scope!
	- Anything that can be declared in ARCHITECTURE can be declared in a block!

		    BLOCK LABEL: BLOCK [guard expression] IS
       			-- Block Header
       			-- Block declarations
    			
			BEGIN
       				Concurrent statements
           				.
           				.
   			END BLOCK [BLOCK LABEL];

- BLOCKS can be nested (The parent block does not have access to the signals in the child block while the child block has access to the signals in parent block!)
It should also be noted that:
		- In concurrent block (non-nested), the signals can have the same names because each signal will be local to its block.
		- In nested blocks, if the signals share the same names, the signal local to a child will override the signal of the parent block.
		For the child block to access the parent block signal, this qualifier is used: Blk1.signal or Blk1.object_names

		blk1 : BLOCK

		BEGIN
  	   			blk2: BLOCK
     				BEGIN
       					Concurrent statements;
     				END BLOCK blk2;

  			Concurrent statements;
		END BLOCK blk1;

GUARDED BLOCK (USUALLY NOT SUPPORTED FOR SYNTHESIS): Using a guard expression (Boolean Expression), a block can be enabled or disabled:

		ARCHITECTURE latch OF latch IS       -- behavioral architecture model of the entity
			BEGIN
				B1: BLOCK (ENABLE= ‘1’)
       				SIGNAL GUARD: BOOLEAN;
      					BEGIN
         					q<= ‘1’ WHEN NOT GUARD ELSE ‘0’;
      					END BLOCK b1;
				END latch;

MAPPED BLOCK SUPER IMPORTANT!!!!! The INPUTS/OUTPUTS of an entity can be mapped to a block contained in that entity thus allowing the entity to use that particular block to manipulate INPUTS/OUTPUTS:

		LIBRARY IEEE;
  		USE IEEE.STD_LOGIC_1164.all;
  		
		-- Depending on the whether the clock is high or low, this entity when used as a component will either AND or OR its input.
		ENTITY blk_exp IS PORT(a,b: 	IN BIT;
     				             c: OUT BIT);
  		END blk_exp;

  		ARCHITECTURE ex1 OF blk_exp IS     -- behavioural architecture model of the entity
  		BEGIN

  			B1: BLOCK (clk= ‘1’)
				-- So this block is used as if it was a component within an entity!!!!    					
				PORT (a1,b1:IN BIT; c1: OUT BIT); -- This block has its own INPUTS a1, b1 and OUTPUT c1)
    				PORT MAP(a1=>a,b1=>b,c1=>c);	  -- We now splice the block to the entity.	
				BEGIN
     					c1<= a1 AND b1;
    			END BLOCK ;
				
			B2: BLOCK (clk= ‘0’)
				-- So this block is used as if it was a component within an entity!!!!    					
				PORT (a1,b1:IN BIT; c1: OUT BIT); -- This block has it's own INPUTS a1, b1 and OUTPUT c1)
    				PORT MAP(a1=>a,b1=>b,c1=>c);	  -- We now splice the block to the entity.
				BEGIN
     					c1<= a1 OR b1;
    			END BLOCK ;

  		END ex1;


ASSERT STATEMENT (CONCURRENT; non-synthesizable):

		    	ASSERT condition
  			REPORT “Message” -- no semicolon!!!
  			SEVERITY expression;



CHAPTER 6
STRUCTURAL MODELLING (GENERICS):

GENERICS: Helps to generalize the design and to make it modular. It is similar to the #DEFINE in C (both create an alias basically).
	- It is a MUST to initialize the generic parameter value before any of its instances is used.
	- Generic parameter can be declared inside:
		1) An entity declaration
		2) A component declaration
		3) A block declarative section

	- Generics can be used in:
		1) Associated ARCHITECTURE BODIES
		2) CONFIGURATIONS
		3) COMPONENT INSTANTIATIONS

- If GENERIC PARAMETER is declared inside a COMPONENT, the GENERIC MAP is used to map the generic parameter of the component with the actual parameter (Pass it from top level down to the component where the GENERIC PARAMETER is declared.

GENERIC MAP:	Statement is similar to PORT MAP statement. Mapping of local generic parameters to parameters of entity can be done by positional association or named association. Generic map statement can be used in component instantiation, in entity-component binding conﬁguration and inside block declarative section.

		Note:  Most of the synthesis tools support only integer values for generics.
     			Example: Consider the example of Nor_g.
Note:  Generic map statement does not end with a semicolon, but is followed by a PORT MAP statement of the component used in case of component instantiations.

	- Example:
	
		LIBRARY IEEE; 
   		USE IEEE.STD_LOGIC_1164.all; 

		ENTITY  half_adder  IS 
			--GENERIC rise_t, fall_t:  TIME := 5ns;          -- entity declaration
			PORT  (		a,b:  IN STD_LOGIC ;
       				 sum, carry:  OUT STD_LOGIC); 
   		END  half_adder;

		ARCHITECTURE  struct  OF  half_adder  IS      -- declarative section of architecture

   			COMPONENT  and_gate  IS  
   				GENERIC rise_t, fall_t :  TIME;  
      				PORT  (x,y:  IN STD_LOGIC; 
        				 z:  OUT STD_LOGIC); 
			END and_gate;

			COMPONENT	 xor_gate IS
				GENERIC rise_t, fall_t: TIME; -- Notice, it’s type TIME
				PORT (l,m: IN STD_LOGIC;
					n: OUT STD_LOGIC);
			END xor_gate; 

			BEGIN
				X1:xor_gate  GENERIC MAP(10 ns,10 ns) PORT MAP(a,b,sum);  
				A1:and_gate GENERIC MAP(rise_t => 10 ns, fall_t => 10 ns) PORT MAP(a, b, carry);   
		END struct;

	- GENERICS with BEHAVIOURAL MODELLING (Use it as #DEFINE/CONSTANTS for modularity)

		LIBRARY IEEE; 
		USE IEEE.STD_LOGIC_1164.all; 

		ENTITY shift_reg  IS 
			GENERIC (n	:  INTEGER := 4; 
P	:  INTEGER := 4	);
			PORT (d, clk,rst 	:  IN 	STD_LOGIC ;
				q	:  OUT 	STD_LOGIC	);
		END shift_reg;

		ARCHITECTURE  behave  OF  shift_reg  IS    -- behavioural architecture model of the entity
    			
		   SIGNAL  intmed:  STD_LOGIC_VECTOR (n-1  DOWNTO  0);
   			
			BEGIN 
    
			P1: PROCESS (rst,clk)         -- declarative part of process
     			
			BEGIN 
      					IF  rst= ‘1’  THEN  
      						intmed<= (OTHERS =>0);
      					ELSIF  clk’ EVENT AND  clk=‘1’  THEN 
      						intmed<=d & intmed’ LEFT DOWNTO  1;
					END IF;  
     			END PROCESS P1; 
   		END  behave;



CHAPTER 7
Subprograms (Functions and Procedures) and Over-Loading:
Both FUNCTIONS and PROCEDURES are sequential just like process statement.
FUNCTIONS return a single value 
PROCEDURES return zero or more values.

FUNCTIONS:
	- DECLARATION: Similar to function PROTOTYPE in C, consists of a FUNCTION NAME, LIST of INPUTs and OUTPUTs.
		FUNCTION func_name (CLASS param1: TYPE; CLASS param2: TYPE) RETURN TYPE;

	- DEFINITION: Just like in C, is the GUTS of a function:
		FUNCTION func_name (CLASS a: TYPE; CLASS b: TYPE) RETURN TYPE;
		--Declarations local to the function
		BEGIN
			--sequential statements;
		RETURN name_of_var;
		END func_name;	-- or END FUNCTION func_name
		
		- Function can be defined inside:
			- ENTITY:
 
				LIBRARY IEEE; 
				USE IEEE.STD_LOGIC_1164.all; 
				
				ENTITY  entity_main  IS 

				PORT (d,clk,rst:  IN STD_LOGIC; 
					      q:  OUT STD_LOGIC);
 
				 FUNCTION  edge_rst(  SIGNAL  a,b:  STD_LOGIC) RETURN STD_LOGIC
				 	SIGNAL res: STD_LOGIC;             -- FUNCTION DEFINITION
				 	BEGIN 
					IF  a = ‘1’  THEN 
						IF  b’ EVENT AND  b=‘1’  THEN 
							res<=‘1’;
						ELSE 
							res<=‘0’;
						END IF; 
					END IF; 
				RETURN  res;
				END  edge_rst;

   				END  entity_main;

			- ARCHITECTURE:

				LIBRARY IEEE; 
				USE IEEE.STD_LOGIC_1164.all;

				ENTITY  fnc_main  IS 
				PORT (d,clk,rst:  IN STD_LOGIC; 
					      q:  OUT STD_LOGIC  );
				END  fnc_main;

				ARCHITECTURE  fnc_main  OF  fnc_main  IS 

				 FUNCTION  edge_rst(  SIGNAL  a,b:  STD_LOGIC) RETURN STD_LOGIC 
				 SIGNAL res: STD_LOGIC;               -- FUNCTION DEFINITION
				 BEGIN 
					IF  a = ‘1’  THEN 
						IF  b’ EVENT AND  b=‘1’  THEN 
							res<=‘1’;
						ELSE 
							res<=‘0’;
						END IF; 
					END IF; 
				 RETURN  res;
				 END  edge_rst;

				BEGIN                -- beginning of executable part of architecture
					IF  edge_rst(rst, clk)  THEN       -- FUNCTION CALL
						q<=d;
					ELSE
						q<=‘0’;
					END IF;
				END fnc_main;




	- ACTUAL PARAMETERS: The actual values passed to a function during the function call for processing.
	- FORMAL PARAMETERS: The values of the INPUTS as identified in the function declaration.
	- RETURN STATEMENT: return the SINGLE expected output from the function.

	- FUNCTION CALL can be a part of a sequential or a concurrent code.
	- The ALLOWED class of INPUT parameters is: SIGNAL and CONSTANT.
	- By default, the CLASS is CONSTANT and the MODE is IN but can be anything for example INTEGER
	- VARIABLE class is allowed within a function.

	- FUNCTION SCOPE:
		- if inside an ARCHITECTURE body alone, the architecture of an entity can access the function. 
		- if inside an ENTITY declaration, all the architectures of that entity can access the function.
		- if inside a PROCESS alone, that particular process alone can access that function. 
		- The functions deﬁned inside a PACKAGE  are accessible across different design units.
- IMPURE FUNCTIONs: can access the SIGNALs, VARIABLEs or CONSTANTs in the PARENTAL unit meaning functions have the scope outside themselves (looks like something to stay away from).
		
			LIBRARY IEEE; 
			USE IEEE.STD_LOGIC_1164.all; 

			ENTITY  fnc_impure  IS 
			PORT (clk,rst:  IN STD_LOGIC; 
				   op:  OUT NATURAL  );
			END  fnc_impure;

			ARCHITECTURE fnc_impure OF fnc_impure IS       
			BEGIN

			 PROCESS
			 CONSTANT seq_mod:NATURAL:=2**5;
			 SUBTYPE seq_no IS NATURAL RANGE 0 TO seq_mod-1;
			 VARIABLE num: seq_no ;

			 IMPURE FUNCTION rand_gen RETURN seq_no IS
			 VARIABLE n: seq_no ;                 -- FUNCTION DEFINITION
			 BEGIN
				num:=(num + 1) MOD seq_mod;
				n:= num;
			 RETURN  n;
			 END  rand_gen;

			 BEGIN
				IF rst = ‘0’ THEN
					op<= 0;
				ELSIF clk’EVENT AND clk=‘1’ THEN
					op <= rand_gen( );
				END IF;
			 END PROCESS;

			END fnc_impure;

PROCEDURES: similar to both FUNCTIONs and COMPONENTs!

	PROCEDURE   proc_name(CLASS  param1: MODE TYPE; CLASS  param2, param3: MODE TYPE);           --  PROCEDURE DECLARATION 
   
	PROCEDURE   proc_name(CLASS  param1: MODE TYPE; CLASS  param2, param3: MODE TYPE) IS         --   PROCEDURE DEFINITION 
  	--Declarations local to procedure body
	BEGIN 
			Sequential statements;
	END  proc_name;

	- Can RETURN zero or more values!
	- All four object CLASSes are allowed, namely: SIGNAL, VARAIBLE, CONSTANT or FILE with input parameters, default being CONSTANT.
 	- MODE of input parameters to procedure has to be speciﬁed.
	- For objects of class SIGNAL, CONSTANT of FILE, all three MODEs are allowed: IN, OUT, INOUT.
	- For objects of class VARIABLE, only MODEs OUT and INOUT are allowed.
	- VARAIBLES are allowed with subprograms due to their sequential nature.
- Unlike the FUNCTIONs, PROCEDUREs are not used with the assignment operator (Some_Signal <= PROCEDURE()). Instead, they are used just like COMPONENTs.
- The entity ports are passed as actual arguments to the procedure in the call in the same order as arguments are speciﬁed in the procedure deﬁnition (similar to COMPONENTs).
- BE CAREFUL: PROCEDUREs can access values of objects from their (PROCEDUREs') parent unit even if the object is not passed as an input argument to the PROCEDURE which may lead to a DISASTER!

		LIBRARY IEEE; 
		USE IEEE.STD_LOGIC_1164.all; 
		USE WORK.proc_pack.all;       -- including the package containing required function

		ENTITY  sev_seg  IS 
		PORT (	a:  IN STD_LOGIC_VECTOR(3 DOWNTO  0);
			b:  OUT STD_LOGIC_VECTOR(7 DOWNTO  0));
		END  sev_seg;

		ARCHITECTURE  sev_seg  OF  sev_seg  IS 
		BEGIN
			seven _seg_ctrl(a,b);                                          -- procedure call
		END sev_seg;
		

	- Difference between FUNCTIONs and PROCEDUREs: 

	FUNCTIONS:						PROCEDURES:
Uses RETURN statement to return a single value. 		Returns any number of values through the parameters passed.
	Only CLASS and TYPE of PARAMETERs are to be specified.		MODE, CLASS, and TYPE are to be specified.
	Accepts 0 or more input arguments with default mode IN.		IN, INOUT and OUT mode of arguments is allowed.
Parameters passed are essentially SIGNAL or CONSTANT(default).	Parameters passed can be SIGNAL, CONSTANT, VARIABLE or FILE objects (default for IN mode: CONSTANT; and for OUT/INOUT: VARIABLE).
	FUNCTION CALL is a part of assignment statement.		PROCEDURE CALL is an independent sequential statement.
	Can NOT have a WAIT statement.				Can have a WAIT statement.	


CHAPTER 8
CONFIGURATIONs and PACKAGEs:

CONFIGURATIONs: Allows the user to specify the ENTITY-ARCHITECTURE pair at run time thus reducing the debug process!

CONFIGURATION config_name OF entity_name IS -- config_name is unique user defined name of this particular configuration
	    FOR architecture_name
FOR component_label:component_name -- p. 126, used with COMPONENT-ENTITY binding (configuring from the upper layer)
		    USE ENTITY.design_library_name.entity_name(architecture_name);
		END FOR;
	    END FOR;
	END config_name;

- Conﬁguration is a collective description of bindings between an entity and an architecture which can act as a single design unit at the time of simulation; in case of absence of default, entity–architecture multiply the architecture bodies of the same entity. 
	
	- CONFIGURATION specifications used for:

- ENTITY-ARCHITECTURE pair configuration also known as DEFAULT CONFIGURATION (Specifying within the entity design file where ENTITY and ARCHITECTURE are contained).
			
			LIBRARY IEEE;
			USE IEEE.STD_LOGIC_1164.all;

			ENTITY conﬁg IS
				PORT(	a: IN STD_LOGIC;
				    	 b: OUT STD_LOGIC);
			END conﬁ g;

			ARCHITECTURE conﬁg1 OF conﬁg IS                -- dataﬂ ow architecture model of the entity
			BEGIN
				b<=not(a) ;
			END conﬁg1;

			ARCHITECTURE conﬁg2 OF conﬁg IS                  -- behavioural architecture model of the entity
			SIGNAL clk: STD_LOGIC;
			BEGIN
				PROCESS(clk)
				IF clk’EVENT AND clk=‘1’ THEN
					b<=not(a) ;
				END IF;
			END PROCESS;
			END conﬁg2;

			CONFIGURATION dataﬂow OF conﬁg IS    --  conﬁguration speciﬁcation for dataﬂow architecture and entity binding
			FOR Conﬁg1	-- Using dataflow CONFIGURATION, the config ENTITY will be bound to config1 architecture
			END FOR;
			END dataﬂow;

			CONFIGURATION behave OF conﬁg IS      --  conﬁ guration speciﬁcation for behavioural architecture and entity binding
			FOR Conﬁg2	-- Using dataflow CONFIGURATION, the config ENTITY will be bound to config2 architecture
			END FOR;
			END behave;

- COMPONENT-ENTITY binding (Specifying from the upper layer/file where COMPONENT is instantiated. This must be the most useful one).
			- (i)   Binding for entity–architecture pair.
				
				Syntax:	
				CONFIGURATION config_name OF component_name IS
				FOR entity_architecture_name 	--current/higher layer where the component is to be instantiated.
					FOR component_label:component_name
					USE ENTITY folder_name.file_name(component_architecture_name); 
--lower layer, where the component is called from.
					END FOR;
				END FOR;
				END conﬁg;


				Example:
					LIBRARY IEEE;
					USE IEEE.STD_LOGIC_1164.all;

					ENTITY fulladder IS
						PORT(A,B,C: IN STD_LOGIC;
						 Sum,Carry: OUT STD_LOGIC);
					END fulladder;

					ARCHITECTURE structural OF fulladder IS
					    SIGNAL C1,S1,C2: STD_LOGIC;
					
					    COMPONENT Half_adder IS
					    PORT( I1, I2:IN STD_LOGIC;
						    S,Ca: OUT STD_LOGIC);
					    END COMPONENT;

					    COMPONENT xor_gate IS
					    PORT(x, y:IN STD_LOGIC;
						    z: OUT STD_LOGIC);
					 END COMPONENT;

					BEGIN
						INST_HA1:Half_adder PORT MAP(A,B,S1,C1);
						INST_HA2:Half_adder PORT MAP(S1,C,Sum,C2);
						INST_XOR:xor_gate PORT MAP(C1,C2,Carry);
					END Structural;

					CONFIGURATION conﬁg OF fulladder IS
					    FOR Structural

						FOR INST_HA1, INST_HA2:Half_adder
						    USE ENTITY work.Half_adder(dataﬂow); -- see pg 125
						END FOR;

  						FOR INST_XOR:Xor_gate
						    USE ENTITY work.Xor_gate(dataﬂow);  -- see pg 125
						END FOR;
					    END FOR;
					END conﬁg
	

- (ii)   Binding for lower-level conﬁgurations. Used when the entity to be used contains multiple configurations within. Thus, in the higher level file where we are instantiating the component, we can use one of its configurations.

					Syntax: 
						CONFIGURATION config_name OF component_name IS 
						    FOR entity_architecture_name
 
							FOR component_label:component_name
							    USE CONFIGURATION library_name.configuration name;
							END FOR;

						    END FOR;
						END config_name 

					Example:
		
						LIBRARY IEEE;
						USE IEEE.STD_LOGIC_1164.all;

						ENTITY fulladder IS
						PORT(A,B,C: IN STD_LOGIC;
						Sum,Carry: OUT STD_LOGIC);
						END fulladder;

						ARCHITECTURE structural OF fulladder IS
						    SIGNAL C1,S1,C2: STD_LOGIC;

						    COMPONENT Half_adder IS
						    PORT(I1, I2:IN STD_LOGIC;
							   S,Ca: OUT STD_LOGIC);
						    END COMPONENT;

						    COMPONENT xor_gate IS
						    PORT(x, y:IN STD_LOGIC;
							    z: OUT STD_LOGIC);
						    END COMPONENT;

						    BEGIN
							INST_HA1:Half_adder PORT MAP(A,B,S1,C1);
							INST_HA2:Half_adder PORT MAP(S1,C,Sum,C2);
							INST_XOR:xor_gate PORT MAP(C1,C2,Carry);
						END Structural;

						CONFIGURATION conﬁg_style2 OF fulladder IS 
						    FOR Structural 
							FOR INST_HA1, INST_HA2:Half_adder
							    USE CONFIGURATION work.conﬁ g_data;-- see page 127
							END FOR;

						    	FOR INST_XOR:Xor_gate
							    USE CONFIGURATION work.xor_data; -- see page 128
							END FOR;
						END FOR;
						END conﬁ g_style2 

PACKAGES:  A collection of components, functions, procedures, data types and other design units stored conveniently in design libraries so that
any piece of code required by any design unit can be called and reused from the stored modules instead of required to be rewritten every time.
(To use the Package created below, the USE clause has to be used as follows: "USE WORK.fnc_pack.all;" where this format is used: FOLDER.VHDL_FILE_CONTAINING_FUNC.ALL_PACKAGES ):
				
				LIBRARY IEEE; 
				USE IEEE.STD_LOGIC_1164.all;
 
				PACKAGE  fnc_pack  IS 
				FUNCTION  vect_int ( SIGNAL  x: BIT_VECTOR) RETURN INTEGER; 
				END  fnc_pack;

				PACKAGE BODY  fnc_pack  IS 
					FUNCTION  vect_int ( SIGNAL  x: BIT_VECTOR) RETURN INTEGER IS 
						VARIABLE res: INTEGER :=0;
						BEGIN 
						FOR  i  IN  0  TO  x’ HIGH  – 1  LOOP 
							res:= res +( 2 ** i) * x(i);
						END FOR; 
						RETURN res;
					END  vect_int;
				END fnc_pack;


		- PACKAGE consists of:
			(i) Package Declaration: Defines the interface of the package
 (ii)Package Body: Needed only when deferred constants are to be initialized, or any subprograms to be defined, or any local declarations.
				Not needed, if package does not have deferred constants or subprograms.
While local declarations are allowed in package body (signals, types, subtypes), their scope is limited only to the package body unless declared in package declarative section which has scope across different design units using it.

			PACKAGE package_name IS
  				--All declarations:
  				--Subprograms declaration;
  				--Type/Data Objects declarations;
  				--Component declarations;
  				--Constants/Deferred constants;
  				--Attributes;
  				--Aliases;
  			USE clauses;
  			END package_name;

			PACKAGE BODY package_name IS (optional)
  				--Deferred constants initialization;
  				--Local declarations, if any;
  				--Subprogram deﬁnitions;
  			END;


			Example:
			
				LIBRARY IEEE;
				USE IEEE.STD_LOGIC_1164.all;

				PACKAGE comp_pack IS
				TYPE state IS (A,B,C,D);
				FUNCTION edge_detect (SIGNAL x:STD_LOGIC) RETURN BOOLEAN;
				CONSATNT m:INTEGER;                                   -- deferred constant since it’s not initialized immidiately
				END comp_pack;

				PACKAGE BODYcomp_pack IS
				CONSTANT m:INTEGER := 5;                                   -- deferred constant

				FUNCTION edge_detect (SIGNAL x:STD_LOGIC) RETURN BOOLEAN IS
				    SIGNAL res:BOOLEAN;
				    BEGIN
					IF x’EVENT AND x=‘1’ THEN
					    res<= ‘1’;
					ELSIF x’EVENT AND x=‘0’ THEN
					    Res<=‘0’;
					END IF;
				RETURN res;
				END edge_detect;

				END comp_pack;

		- Using PACKAGEs:

			USE Library_name.Package_name.component_name;  --  includes only the named component from the package 
			
			Or
  			
			USE Library_name.Package_name.subprogarm_name;   --  includes only the named subprogram from the package

  			Or

  			USE Library_name.Package_name.all;      -- includes all the items from the package


CHAPTER 9:
ADVANCED PROGRAMMING CONCEPTS

ATTRIBUTES: Characteristics of the data depending on its type and class. Can be predefined or user-defined.

	- Value ATTRIBUTES: return a simple value.

		- VALUE ARRAY ATTRIBUTE: A'LENGTH: gives the number of values in an array range (size of array)

	- VALUE TYPE ATTRIBUTE: Gives the bounds of the type which can be physical, enumeration, integer or floating type or subtype

			- T'LEFT: Left bound of a type or subtype
			- T'RIGHT: Left bound of a type or subtype
			- R'TYPE: Right bound of a type or subtype
			- T'LOW: Lower bound of a type or subtype
			- T'HIGH: Upper bound of a type or subtyp
			- T'ASCENDING: Returns BOOLEAN value TRUE if the 'T' of the type TO, and false if it is of type DOWNTO.

			- Look into B'STRUCTURE and B'BEHAVIOUR.

	- Function ATTRIBUTES: Take an input argument and make a function call to invoke the attribute. Act on SIGNALs, ARRAY, TYPEs.
		
		FUNCTION TYPE ATTRIBUTES:

			- T'POS(X): Gives position number of 'X' in 'T'.
			- T'VAL(X): Gives a value corresponding to position number indicated by 'X'
			- T'SUCC(X): Gives value in type 'T' next to 'X'
			- T'PRED(X): Gives value in type 'T' preceding 'X'
			- T'LEFTOF(X): Gives value in type 'T' which is in the left of 'X'
			- T'RIGHOF(X): The string representation of 'X' in 'T'
			- T'VALUE(X): Value of type 'T' whose string representation is 'X'

		FUNCTION ARRAY ATTRIBUTES:

			- A'LEFT(N): Gives value to left of N in 'A'
			- A'RIGHT(N): Gives value to right of N in 'A'
			- A'LOW(N): Gives lower bound of index range 'N'
			- A'HIGH(N): Gives upper bound of index range 'N'

				If not speciﬁed n=1 by default. 
Note:   For ascending ranges A’Left(n) is the same as A’Low(n) and A’Right(n) is the same as A’High(n) whereas for descending ranges A’left(n) is the same as A’High(n) and A’right(n) is the same as A’Low(n).  

		FUNCTION SIGNAL ATTRIBUTES: If S is a signal, then:

			- S'EVENT: Returns TRUE if an event occurred on a signal S in the current DELTA (clock period).
- S'ACTIVE: Returns TRUE if signal S is active (the signal is considered active if the new value is assigned to it even when the new value is the same as the old value, while an event is said to occur on a signal only when the new value is different from the old one).
			- S'LAST_EVENT: Returns time elapsed since the last event on signal S.
			- S'LAST_ACTIVE: Returns time elapsed since the last time signal was active.
			- S'LAST_VALUE: Returns the value of S, before the last event.

Note :  Attribute ‘Active and ‘Event are different as ‘ACTIVE and ‘LAST_ACTIVE are invoked when a transaction takes place while ‘EVENT and ‘LAST_EVENT are invoked when an event occurs. Transaction is the change in the value of the signal or in or inout port even when no change in the value occurs at the output port or the signal.


		---------------------------------------------------
		LIBRARY IEEE; 
		USE IEEE.STD_LOGIC_1164.all; 

		ENTITY  p_attri  IS 
		PORT (	i1	:OUT INTEGER; 
                			i2,i3	:OUT BOOLEAN ); 
   		END  p_attri;

		ARCHITECTURE  behave  OF  attri  IS                   --  behavioural architecture model of the entity
		TYPE  attrib  IS  ( a,b,c,d,e);
		SUBTYPE  s_attrib  IS  attrib  RANGE  e  DOWNTO  c;
		SIGNAL  i4,i5,i6,i7,i8,i9,i10,i11,i12: attrib;
		BEGIN 
			i1<=attrib’Pos(c);
			i2<=attrib’Ascending;
			i3<=s_attrib’Ascending;
			i4<=attrib’Left;
			i5<=attrib’Right;
			i6<=attrib’Low;
			i7<=attrib’High;
			i8<=attrib’Val(4);
			i9<=attrib’Succ(b);
			i10<=attrib’Pred(b);
			i11<=attrib’Image(b);
			 i12<=attrib’Value(“b”);
		END  behave;
 
		OUTPUT/RESULT: 
		i1 = 2
		i2=true
		i3 =false
		i4 =a
		i5=e
		i6=a
		i7=e
		i8=e
		i9=c
		i10=a
		i11= “b”
		i12= b

		---------------------------------------------------
		ATTENTION!!!!!!!!:Image and value attributes are not synthesizable with Xilinx.
		---------------------------------------------------

		LIBRARY IEEE; 
		USE IEEE.STD_LOGIC_1164.all; 

		ENTITY  p_attri  IS 
		PORT (      i1,i2,i3,i4,i7:OUT INTEGER; 
               				 i8:OUT BOOLEAN ); 
		END  p_attri;

		ARCHITECTURE  behave  OF  p_attri IS              --  behavioural architecture model of the entity
		SIGNAL  Attrib,i5,i6:  STD_LOGIC_VECTOR (7  DOWNTO  0)
		BEGIN 
			i1<=attrib’Low;
			i2<=attrib’High;
			i3<=s_attrib’Left;
			i4<=attrib’right;
			i5<=attrib’Range;
			i6<=attrib’Reverse_range;
			i7<=attrib’Length;
			i8<=attrib’ascending;
		END  behave;

		OUTPUT: 
		i1= 0
		i2=7
		i3=7
		i4=0
		i5=7 downto 0;
		i6=0 to 7
		i7=8
		i8=FALSE
		---------------------------------------------------

		LIBRARY IEEE; 
		USE IEEE.STD_LOGIC_1164.all;
 
		ENTITY  fnc_attrib  IS 
		PORT (d,clk:IN STD_LOGIC; 
                	  		q:OUT STD_LOGIC ); 
		END  fnc_attrib;

		ARCHITECTURE  behave  OF  fnc_attrib  IS             -- behavioural architecture model of the entity
		CONSTANT  setup_time: TIME :=10 ns;
		BEGIN 
		    PROCESS (d,clk)
 		    BEGIN 
			IF  clk’ EVENT AND  clk=‘1’  AND  clk’ LAST_VALUE =‘0’  THEN 	– not sure why we need the AND part…
				ASSERT  (d’ LAST_EVENT  >= setup_time)
				REPORT  “set up condition violated”
				SEVERITY ERROR; 
				
				q<=d; 

			END IF; 
		    END PROCESS; 
		END  behave;
		---------------------------------------------------

	- Signal ATTRIBUTES: Applied on signals and create new signals in turn.

		- S'DELAYED(T): Returns a signal of types same as S but delayed by specified time T.
- S'STABLE(T): Returns boolean TRUE or FALSE. TRUE if signal had no events for specified time. Works just like S'Event, but is less efficient than S'Event.
		- S'QUIET(T): Returns boolean TRUE or FALSE. True if the signal had no transactions/events for specified time.
		- S'TRANSACTION: Returns a BIT value that toggles for every transaction or event that occurs on a reference signal.

Function attributes for signals and signal attributes are different. Signal attributes create new signals invoking events when used in concurrent statements whereas function attributes for signals do not create new signals; they only return the value for the attribute. So, signal attributes can be used wherever a signal is expected as a sensitivity list whereas function signal attributes cannot be used as independent signals. Example 9.5 shows the use of signal attribute S’TRANSACTION.

		LIBRARY IEEE; 
   		USE IEEE.STD_LOGIC_1164.all; 

   		ENTITY  sig_attrib  IS 
		PORT ( 	a: IN STD_LOGIC; 
			b: OUT STD_LOGIC ); 
		END  sig_attrib;

		ARCHITECTURE  behave  OF  sig_attrib  IS           -- behavioural architecture model of the entity
		BEGIN 
			PROCESS (a‘Transaction)
			BEGIN 
				IF  a’ TRANSACTION =‘1’  THEN 
					b<=  NOT  (a);
				END IF; 
			END PROCESS; 
		END  behave;


	- Type ATTRIBUTES: They are applied on a type and return.

		- T'BASE: Returns the base type of T. Used with physical, enumeration, floating or integer.

	- Range ATTRIUTES: Applicable to a range of data types. Used with arrays.
	
		- T'RANGE: Returns the range in the order specified (a to b, or b DOWNTO a)
		- T'REVERSE_RANGE: Returns the range in the reverse order.

ALIAS: Declares an alternate name for all or part of the VHDL object: ALIAS name [:TYPE] IS VHDL_object/construct [SIGNATURE]
	- ALIAS is a keyword.
	- name is an identifier provided by the user.
- TYPE (optional and required when alias created for VHDL object alone) is the data type which can be SIGNAL, VARIABLE, CONSTANT, FUNCTION, TYPE or LITERAL.
	- SIGNATURE is required when alias created for a subprogram or enumeration literal.

		Example: SIGNAL a: STD_LOGIC_VECTOR(7 DOWNTO 0);
			 ALIAS a1: STD_LOGIC_VECTOR(3 DOWNTO 0) IS a(7 DOWNTO 4);

FINISH THE REST!!!!
SIGNATURE???????????
GENERATE






MODE, CLASS, TYPE

```