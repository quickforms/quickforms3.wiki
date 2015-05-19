Related DAO Code
```javascript
public String getResultSet(String app,String queryLabel, List<LookupPair> params, String whereclause) throws Exception {
        connect();
        String jsonRS="";
        System.out.println("gettingQuery "+queryLabel);
        String preparedQuery = getQuery(app,queryLabel); ///// Get query from database
        if(whereclause != null)
            preparedQuery = preparedQuery.replace("%WHERECLAUSE%", " where "+ whereclause+" ");
        System.out.println("Found Query "+preparedQuery);
        conn.setAutoCommit(false);
        PreparedStatement pst = conn.prepareStatement(preparedQuery);

        if(params != null){ /// add parameters to the query (if any)
            int i=0;
            for(LookupPair param : params)
            {
                System.out.println(param.left+" "+param.right);
                if(isNumber(param.right))
                {
                    pst.setInt(++i, Integer.parseInt(param.right));
                }
                else
                {
                    pst.setString(++i, param.right);
                }
            }
        }
        System.out.println(pst.toString());
        
        ResultSet rs = pst.executeQuery(); /// run query to get the results
        jsonRS = resultSetToJSON(rs);
        conn.setAutoCommit(true);
        disconnect();
        return jsonRS;
    }
```