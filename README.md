# ziro_2-
كود الاختيار العشوائي من إلقامه (دفع الحساب )#
import random
print("اختيار أسم عشوائي لكي يدفع الحساب")
name=input("ادخل الاسماء وضع فاصله بين كل اسم").split(",")
nombar_len=len(name)-1
ran_nombar=random.randint(0,nombar_len)
print(f"سيدفع الحساب:{name[ran_nombar]}")
