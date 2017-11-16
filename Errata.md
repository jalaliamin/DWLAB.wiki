Welcome to the DWLAB wiki!

Here, I will post Erratas!
I will update the kindle version of the book after January 2018, and I will apply these Erratas!

---------------------------------------------------

Errata 1 - The DW lab book: ETL Lab

There is a wrong figure in the lab book (Figure 37 Date Dimension Data Flow). You need to select the blue (not red) arrow from lookup component to the Date Dimension component in definition of the Date Dimension Data Flow. Then, SSIS will ask you to choose the data that should be passed to the date dimension. Then, you need to select the "Lookup No Match output" as shown in the attached figure. These are steps that should be done for these sentences at Page 56-57, location 981-990:

Drag the non-matching rows flow from the Lookup to the “OLE DB destination” component.
You can rename it to “Not exists data” if you want.


---------------------------------------------------

Errata 2 - The DW lab book: ETL Lab

I forgot to mention the setting for two sorts in the ETL process for populating the fact table.
It is related to the first two sort component that you have. They should be sorted based on the JoinKey.
