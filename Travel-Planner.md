Welcome to the Travel-Planner wiki!

# Team
Maneesha Prasad Kondisetty 

Ashish Sharma 

Rama Krishna Reddy Bellamkonda 

# The problem
Travel planning can be stressful and demanding. Things to do while planning range from making numerous bookings, keeping track of those bookings made on various applications/websites, picking places to eat, figuring out things to do while visiting the place, searching for any events, planning some activities and the list is never ending . So, there is a lot of tracking, checking and comparison to do on multiple platforms which might be cumbersome.


# Idea for the project
Customers who are interested in travel, have to go through a few different mobile applications to get information regarding Hotel, Restaurant and Activities. In the Travel Planner application, customers can download one application to get all the information. This will help customers to easily plan their travel without thinking about which mobile application to use and need not spend money on lucrative businesses that will run ads and can make user wait on several screens.

# Project design
### For our project we used the fragments architecture to easily navigate from the home screen. We used the fragments to provide travelers with the most common sought after information, this includes places to stay, places to eat, and places to explore.
### We added an engaging animated splash screen when the user first launches the application.
### When the application loads the main activity, the explore module is displayed first.
### Next we designed the look of each module in the layout. We used elements like buttons, listviews, spinners, etc.
### We added adapter classes to display items in our lists.
### To finish out the listview we created classes for items being displayed.
### To gather and display information, we used an API for each of the modules.
* The explore module uses the NPS API to get information about parks.
* The stay module uses the Amadeus API to get information about hotels.
* The eat module uses the Foursquare API to get information about restaurants.
### We also added a database to the eat module to store searched data
### Finally, over the last iteration we made tweaks to the code to enhance both the UI and UX.

## Code Snippets:

### Opening animation for travel planner:
``` 
        ImageView imageView = this.findViewById(R.id.launcher_gif);
        Glide.with(this).asGif().load(R.drawable.launcher).into(imageView);

        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {

                Intent i = new Intent(SplashActivity.this, MainActivity.class);
                startActivity(i);
                finish();
            }
        }, 8000); 
```

### Working with spinners from UI to get the data in the backend.
```
        go_clicked.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String selected_location = spinner.getSelectedItem().toString();
                int position= selected_location.indexOf("-");
                String substring_selected_location = selected_location.substring(position+1);
                fetchResults(substring_selected_location);
                Log.d(TAG, "onClick: " + substring_selected_location);
            }
        });
```

### Using SQLite to store history of User:
```
    public boolean addVenue(Venue venue) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues cv = new ContentValues();
        cv.put("name", venue.getName());
        cv.put("context", venue.getContextLine());
        cv.put("address", venue.getFormattedaAddress());

        long insert = db.insert(TABLE_NAME, null, cv);
        if(insert==-1) {
            return false;
        }
        return true;
    }

    public List<Venue> fetch() {
        List<Venue> results =  new ArrayList<>();
        String query = "select * from "+ TABLE_NAME +" order by id desc limit 10";
        SQLiteDatabase db = this.getReadableDatabase();
        Cursor cursor = db.rawQuery(query, null);
        Log.d(TAG, "fetch: ");

        if(cursor.moveToFirst()) {
            do {
                Venue v = new Venue();
                v.setName(cursor.getString(1));
                v.setContextLine(cursor.getString(2));
                v.setFormattedaAddress(cursor.getString(3));;
                results.add(v);
            } while(cursor.moveToNext());
        } else {

        }
        cursor.close();
        db.close();
        Log.d(TAG, "fetch: " + results);
        return results;
    }
```

### Fetch results using stateCode with NPS API:
```
    public void fetchResults(String stateCode) {
        String urlFinal = url1 + stateCode + url2;
        AsyncHttpClient client = new AsyncHttpClient();
        Log.d(TAG, "fetchResults: " +  stateCode);
        client.get( urlFinal, new JsonHttpResponseHandler() {
            @Override
            public void onSuccess(int statusCode, Header[] headers, JSONObject response) {
                Log.d(TAG, "onSuccess: " + statusCode);
                try {
                    List<Activity> activityList = new ArrayList<>();
                    JSONArray datas = response.getJSONArray("data");
                    for(int k=0; k< datas.length(); k++) {
                        JSONObject data = datas.getJSONObject(k);
                        Activity a = new Activity();
                        a.setFullName(data.getString("fullName"));
                        a.setDescription(data.getString("description"));
                        a.setDirectionsUri(data.getString("directionsUrl"));
                        JSONArray activities = data.getJSONArray("activities");
                        int len = activities.length();
                        String[] activity = new String[len];
                        for(int i=0; i<len; i++) {
                            activity[i] = activities.getJSONObject(i).getString("name");
                        }
                        a.setActivities(activity);
                        activityList.add(a);

                    }
                    ActivityAdapter adaptorA = new ActivityAdapter(getContext(), R.layout.explore_list_item, (ArrayList<Activity>) activityList);
                    mListView.setAdapter(adaptorA);

                } catch (JSONException e) {
                    e.printStackTrace();
                }
            }
            @Override
            public void onFailure(int statusCode, Header[] headers, Throwable throwable, JSONObject errorResponse) {
                Log.d(TAG, "onFailure: code:" + statusCode);
                Log.d(TAG, "onFailure: " + errorResponse);
            }
        });
    }
```

# The Travel Planner in action
### When the application is first launched the user is welcomed by the animated splash screen.
![splash](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/splash.png)
### The user starts in the explore activity but can click to go to the stay or eat activity using the bottom navigation.
## Explore activity
### The user can use the drop down menu to select from the listed states.
![explore](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/exploremenu.png)
### Pressing the go button loads parks in the state and provides the names, description and the activities offered at the park.
![explore](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/exploresearch.png)
### Clicking on one of these parks opens the browser to the official Nation Park Service website to provide additional information.
![explore](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/explorewebsite.png)
## Stay activity
### The user can use the drop down menu to select from the listed states.
![stay](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/staymenu.png)
### Pressing the go button loads hotels in the state and provides the names, ratings and the price of the hotels.
![stay](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/staysearch.png)
## Eat activity
### The user is asked to enter a location and the type of food they want to search.
### Pressing the go button loads the restaurants that offer the type of food in the area that the user chose.
![eat](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/eatsearch.png)
### The restaurants name and address are displayed in the results and clicking on them opens Google Maps to get directions to the restaurant.
![eat](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/eatmap.png)
### Pressing the history button allows the user to see the restaurants they previously searched and clicked for quick access.
![eat](https://github.com/ramakrishna0/Travel-Planner/blob/main/Documentation/eathistory.png)

# Conclusion
For this project we wanted to create an application that could be useful in a real world scenario. We used things we learned in class and in our ICPs to create a fully functional and helpful app with a great UI and UX that can be useful for travelers to plan their trips.