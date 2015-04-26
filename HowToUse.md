## How to Use

These scripts can be used to complete an exploratory literature review using data downloaded from Web of Knowledge.

### Manually

You can download, install and use our scripts directly. See steps below.

1. Go to Web of Knowledge [website](http://webofknowledge.com/) and select the Web of Science Core Collection from the dropdown menu. 
2. Search for literature.
3. Download data. Select Save to Other File Formats from the dropdown menu, enter the range of records (max 500 records for one download), and download Full Record and Cited References. File format should be Tab-delimited (Win) or Tab-delimited (Mac). If you need more than 500 records, repeat the download.
4. Put the downloaded files into the input folder.
5. Open exploration.Rmd with RStudio and press Knit HTML -button. The script will combine the downloaded data into a single file, process it and create visualizations. The results are saved as a HTML-file exploration.html.

See detailed instructions instructions with screenshots for manual processing steps and installation at https://sites.google.com/site/bibliometricdatavisualization/instructions

### Using the Online Analysis Server

_Alternatively_ you can upload files to [our online analysis server](http://ct100020vir6.pc.lut.fi:3000/). The service is in early beta testing so we appreciate reporting of issues to the [project issues page](https://github.com/aknutas/nails/issues) or as a private Twitter message to [@aknutas](https://twitter.com/aknutas). You can follow the steps below or view a brief [video tutorial](http://youtu.be/tOHYWuYglKk) on how to get started.

1. Go to Web of Knowledge [website](http://webofknowledge.com/) and select the Web of Science Core Collection from the dropdown menu. 
2. Search for literature.
3. Download data. Select Save to Other File Formats from the dropdown menu, enter the range of records (max 500 records for one download), and download Full Record and Cited References. File format should be Tab-delimited (Win) or Tab-delimited (Mac). If you need more than 500 records, repeat the download.
4. Compress the resulting files into a single ZIP archive and upload them to the online analysis server at [hammer.nailsproject.net](http://hammer.nailsproject.net/).
5. Download the results from the web page after the server has processed through the queue.

The script also creates node and edge tables for author and citation networks that can be loaded to Gephi for further exploration.