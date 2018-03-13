
def nec_cb(nec, a, c, r)
    print(a, c, r)				# Address, Command, Repeat

from necir import NecIr
nec = NecIr()
nec.callback(nec_cb)