Code Snippets

### Shift Register:

```
constant SHIFT_REG_DEPTH : positive := 5;
type shift_reg_type of array (SHIFT_REG_DEPTH downto 1) of my_record;
signal shift_reg : shift_reg_type;
.
.
.
begin
.
.
.
sr_proc: process(clk)
begin
    if rising_edge(clk) then
        shift_reg <= shift_reg(SHIFT_REG_DEPTH-1 downto 1) & new_data;
    end if;
end process sr_proc;
```