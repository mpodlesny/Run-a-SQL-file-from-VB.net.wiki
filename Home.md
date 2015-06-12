            Dim strCONN As String = "Data Source=" & dbSERVER & ";Initial Catalog=" & dbDATABASE & ";User ID=" & dbUSERNAME & ";Password=" & dbPASSWORD
            Dim sqlConn As New SqlConnection(strCONN)
            sqlConn.Open()

            ' Create a stream to read the sql file
            Dim reader As StreamReader = New StreamReader(strProcedureFileName)

            ' Read the contents of the file into a string variable
            Dim sqlScript As String = reader.ReadToEnd()
            sqlScript = sqlScript.Replace("GO", ";")

            ' Execute the sql on the database
            Dim command As New SqlCommand(sqlScript, sqlConn)
            command.ExecuteNonQuery()

            Return True
            sqlConn.Close()
            sqlConn = Nothing