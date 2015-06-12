1] Set our connection:

            Dim strCONN As String = "Data Source=" & dbSERVER & ";Initial Catalog=" & dbDATABASE & ";User ID=" & dbUSERNAME & ";Password=" & dbPASSWORD

2] Connect and open the database

            Dim sqlConn As New SqlConnection(strCONN)
            sqlConn.Open()

3] Read the contents of the SQL file which, in this example, is being held in the variable name strProcedureFileName

            ' Create a stream to read the sql file
            Dim reader As StreamReader = New StreamReader(strProcedureFileName)

4] Take the contents of our SQL file and assign it to our string variable by reading the entire file all the way until the end

            ' Read the contents of the file into a string variable
            Dim sqlScript As String = reader.ReadToEnd()

5] Commands in VB.net do not recognize the keyword "GO" and must be replaced with a semi colon ";"

            sqlScript = sqlScript.Replace("GO", ";")

6] Execute the script

            ' Execute the sql on the database
            Dim command As New SqlCommand(sqlScript, sqlConn)
            command.ExecuteNonQuery()

7] Dispose of our connection

            sqlConn.Close()
            sqlConn = Nothing

NOTES: All SQL files must being with either CREATE or ALTER commands