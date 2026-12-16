1. sdc (other than regular) - input- output delay requirement of all ports relative to clock transition.
    a. load and drive strength ??? to top_level_ports. (back from pd)
2. multicycle and false path.

3. SDC time units - needs changes: modes: functional and ops_behavorial which impacts timing histogram. set of contraints controls the mode.
4. read_sdc <f> .gz as well. write_sdc > 
5. set_input_delay 0.5 [list of inputs] set_clock_latency set_constraint_mode.

6.genus:> set_time_unit -picoseconds set_load_unit -femtofarads recommended. set_load from library pin 

7. derive_clocks, filters, find, get_unix_variable
get_unix_variable remove_attribute set_capacitance set_connection_class set_critical_range set_drive_resistance set_fix_multiple_port_nets set_local_link_library set_max_area set_min_porosity set_propagated_clock set_wire_load_min_block_size
read_sdc -stop_on_errors

8.  Insertion delay/latency - Uncertainty - skew and jitter. slew time. 

9. clock - one rising one falling per period - applied design objects input ports - clockpins of f - mapped cell - hierarchical boundary pins -

10. cost group - for each (including generated).

11. rising edge default - period, name on object. - create object over it   : create_generated_clock source, divide_by
     -waveform {2 8} 20 percent for rising edge , falling edge after 80. 
       20 to 80 is 60 percent duty cycle. -edges option.
12. No need of false path between different clock group.

13. input clock pin and clock object name same - clash - -domain arg for domain naming- automatic false path
14. first sequential element only (fastest path from clock source) - the source defined on the pin. = source latency 

          max latency - launching edge - min latency at capture edge.
          network_latency_fall_max  

          values set on pin precendent. this is tradition set_clock_latency.

        source latency separate and can be clubbed with set_input_delay.

15. 