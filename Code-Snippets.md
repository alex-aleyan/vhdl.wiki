Code Snippets

### Shift Register:

```
constant SHIFT_REG_DEPTH : positive := 5;
type shift_reg_type of array (SHIFT_REG_DEPTH downto 1) of my_record;
signal shift_reg : shift_reg_type;

function clear_my_record return shift_reg_type is 
    variable a_var shift_reg_type : 
begin
    a_var.field1 := '0';
    a_var.field2 := '0';
    a_var.field3 := '0';
    return a_var;
end function clear_my_record 
.
.
.
begin
.
.
.
sr_proc: process(clk)
begin
    if reset = '1' then
        shift_reg <= clear_my_record;
    elsif rising_edge(clk) then
        shift_reg <= shift_reg(SHIFT_REG_DEPTH-1 downto 1) & new_data;
    end if;
end process sr_proc;
```


### Deserializer:

```
deserializer_proc: process(clk, rst)
begin
    if reset = '1' then
        shift_reg <= clear_my_record;
    elsif rising_edge(clk) then
        shift_reg <= shift_reg(SHIFT_REG_DEPTH-1 downto 1) & new_data;
    end if;
end process sr_proc;
```