# Web Scraper Bot - Java Implementation

A comprehensive web scraping bot for extracting data from websites like real estate listings and stock prices.

## Project Structure

- **WebScraperBot.java** - Main entry point demonstrating the bot functionality
- **WebScraper.java** - Base utility class with HTML parsing and content extraction methods
- **RealEstateListing.java** - Data model for real estate listing information
- **RealEstateScraper.java** - Real estate data scraper implementation
- **StockData.java** - Data model for stock price information
- **StockScraper.java** - Stock price scraper implementation

## Features

### Core Functionality
- ✅ HTML content fetching with proper headers and user agent
- ✅ Text extraction between delimiters
- ✅ HTML tag removal and text cleaning
- ✅ Multiple occurrence extraction
- ✅ Numeric value extraction from text
- ✅ Error handling and fallback to mock data

### Data Models
- **Real Estate**: Address, price, bedrooms, bathrooms, square footage, type
- **Stocks**: Symbol, price, change %, volume, high/low, exchange

## Getting Started

### 1. Compile the Project
```bash
javac *.java
```

### 2. Run the Bot
```bash
java WebScraperBot
```

## Output Example

```
=== Web Scraper Bot ===

1. Real Estate Listings Scraper
----------------------------------------
Found 3 listings:

RealEstateListing {
  Address: 123 Oak Street
  City: San Francisco, CA 94102
  Price: $850000.00
  Bedrooms: 3 | Bathrooms: 2
  Square Feet: 1500
  Type: House
  URL: https://example-realestate.com/listing/123
}

2. Stock Prices Scraper
----------------------------------------
Found 5 stocks:

StockData {
  Symbol: AAPL (NASDAQ)
  Company: Apple Inc.
  Current Price: $178.50
  Change: ▲ 0.73%
  High: $180.25 | Low: $176.80
  Volume: 52,500,000
  Exchange: NASDAQ
  Last Updated: 2026-02-27T...
}
```

## Advanced Usage with Jsoup Library

For production use, integrate **Jsoup** for robust HTML parsing:

### 1. Add Jsoup Dependency
Download from: https://jsoup.org/download

### 2. Example with Jsoup
```java
import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.nodes.Element;
import org.jsoup.select.Elements;

public class RealEstateScraperWithJsoup {
    public List<RealEstateListing> scrapeListings(String url) throws IOException {
        Document doc = Jsoup.connect(url).userAgent(USER_AGENT).get();
        Elements listings = doc.select("div.listing");
        
        List<RealEstateListing> results = new ArrayList<>();
        for (Element listing : listings) {
            String address = listing.select("h3.address").text();
            String city = listing.select("span.city").text();
            String state = listing.select("span.state").text();
            double price = Double.parseDouble(
                listing.select("span.price").text()
                    .replaceAll("[^0-9.]", "")
            );
            // ... extract other fields
            results.add(new RealEstateListing(...));
        }
        return results;
    }
}
```

## Real Data Sources

### Real Estate Data
- Zillow API (requires API key)
- Realtor.com API
- MLS data providers
- Custom website scraping

### Stock Price Data
- Yahoo Finance API
- Alpha Vantage (requires API key)
- IEX Cloud API
- Financial data providers

## Best Practices

1. **Respect robots.txt**: Always check and respect website policies
2. **Rate Limiting**: Add delays between requests to avoid overloading servers
3. **Error Handling**: Implement robust error handling for network issues
4. **User Agents**: Use realistic user agent strings
5. **Caching**: Cache data to reduce repeated requests
6. **Proxies**: Consider using proxies for large-scale scraping
7. **Legal Compliance**: Ensure compliance with website terms of service

## Adding Rate Limiting

```java
public class RateLimiter {
    private long lastRequestTime = 0;
    private long delayMs = 1000; // 1 second between requests
    
    public void throttle() throws InterruptedException {
        long elapsed = System.currentTimeMillis() - lastRequestTime;
        if (elapsed < delayMs) {
            Thread.sleep(delayMs - elapsed);
        }
        lastRequestTime = System.currentTimeMillis();
    }
}
```

## Adding Data Export

```java
import java.io.*;

public class DataExporter {
    public static void exportToCSV(List<RealEstateListing> listings, String filename) 
            throws IOException {
        try (PrintWriter writer = new PrintWriter(new FileWriter(filename))) {
            writer.println("Address,City,State,Zip,Price,Beds,Baths,SqFt,Type,URL");
            for (RealEstateListing listing : listings) {
                writer.printf("%s,%s,%s,%s,%.2f,%d,%d,%.0f,%s,%s\n",
                    listing.getAddress(),
                    listing.getCity(),
                    listing.getState(),
                    listing.getZipCode(),
                    listing.getPrice(),
                    listing.getBedrooms(),
                    listing.getBathrooms(),
                    listing.getSquareFeet(),
                    listing.getPropertyType(),
                    listing.getListingUrl()
                );
            }
        }
    }
}
```

## Database Integration

```java
import java.sql.*;

public class DatabaseStorage {
    private String dbUrl = "jdbc:mysql://localhost:3306/scraper_db";
    private String dbUser = "root";
    private String dbPassword = "password";
    
    public void saveRealEstateListing(RealEstateListing listing) throws SQLException {
        String sql = "INSERT INTO listings (address, city, state, zip, price, beds, baths) VALUES (?, ?, ?, ?, ?, ?, ?)";
        try (Connection conn = DriverManager.getConnection(dbUrl, dbUser, dbPassword);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            pstmt.setString(1, listing.getAddress());
            pstmt.setString(2, listing.getCity());
            pstmt.setString(3, listing.getState());
            pstmt.setString(4, listing.getZipCode());
            pstmt.setDouble(5, listing.getPrice());
            pstmt.setInt(6, listing.getBedrooms());
            pstmt.setInt(7, listing.getBathrooms());
            pstmt.executeUpdate();
        }
    }
}
```

## Troubleshooting

- **Connection timeout**: Increase timeout value or check internet connection
- **403 Forbidden**: Website blocking scraper, try different user agent
- **Empty results**: Verify selector paths match current website structure
- **Rate limited**: Add delays between requests

## License

MIT License - Feel free to use and modify

## Author

Web Scraper Bot Creator - 2026
