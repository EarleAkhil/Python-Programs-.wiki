Welcome to the Python-Programs- wiki!
import random as r
#function for otp generation
def otpgeneration():
    """
    function otpgen for generating 4 digits otp pin

    """
    otp= ""
    for i in range(4):
        otp+=str(r.randint(1,9))
    print("your one time password  is ")
    print(otp)
otpgeneration()