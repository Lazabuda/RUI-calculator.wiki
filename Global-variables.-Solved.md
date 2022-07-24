I have some problems with global variables. So, now the structure is:

voltage_dividerR1_result = None
voltage_dividerR2_result = None
voltage_dividerVout_result = None

def voltage_divider_calc_R1():
    global voltage_dividerR1_result
    global voltage_dividerR2_result
    global voltage_dividerVout_result

    voltage_dividerR1_result = Label(Calc_interface.voltage_divider_window, text=str(int(R1_result)) + " Ohm" ,fg='darkblue')
    voltage_dividerR1_result.grid(row=5, column=1, sticky="e")