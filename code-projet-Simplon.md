from tkinter import*

root=Tk()
root.title("simplon formulaire")
root.geometry("600x470")
root.resizable(False,False)

def enregistrer():
    print("inscription")

Label(root,text="simplon formulaire ", font="arial 25").pack(pady=50)

Label(text="ton nom",font=23).place(x=100,y=150)
Label(text="ton prenom",font=23).place(x=100,y=200)
Label(text="ton numero",font=23).place(x=100,y=250)
Label(text="ton Email",font=23).place(x=100,y=300)
#entree
nomValue=StringVar()
prenomValue=StringVar()
numeroValue=StringVar()
emailValue=StringVar()

nomEntry=Entry(root,textvariable=nomValue,width=30,bd=2,font=20)
prenomEntry=Entry(root,textvariable=prenomValue,width=30,bd=2,font=20)
numeroEntry=Entry(root,textvariable=numeroValue,width=30,bd=2,font=20)
emailEntry=Entry(root,textvariable=emailValue,width=30,bd=2,font=20)




nomEntry.place(x=200,y=150)
prenomEntry.place(x=200,y=200)
numeroEntry.place(x=200,y=250)
emailEntry.place(x=200,y=300)


#button
checkValue=IntVar
checkbtn=Checkbutton(text="rappeler de moi?",variable=checkValue)
checkbtn.place(x=200,y=340)

Button(text="s'inscrir",font=20,width=11,height=2,command= enregistrer).place(x=250,y=380)








root.mainloop()