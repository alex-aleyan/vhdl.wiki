### concatenate
[reference](https://forums.xilinx.com/t5/Design-Methodologies-and/VHDL-others-for-highest-part-of-the-vector/td-p/814140)

Single-assignment:
```
din <=  (26x"0"  , flt_out(37 downto 32)) ; -- vhdl 2008
din <= x"000000" & "00" & flt_out(37 downto 32); 
din <= (31 downto 6 => '0') & flt_out(37 downto 32);
din <= (1 to 26 => '0') & flt_out(37 downto 32);
din <= 26x"0"  & flt_out(37 downto 32); -- 2008
```
Multi-assignment:
```
din(31 downto 6) <= (others => '0');
din(5 downto 0)  <= flt_out( ... );
```