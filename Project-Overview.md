# Introduction

> Industry: The business operates in the online service marketplace industry, connecting customers with local contractors in interior remodeling such as flooring, painting, countertops, and more.

Idea Behind the Mobile App: The idea behind our mobile app stemmed from the growing need for a convenient and efficient platform that simplifies the process of finding and hiring local service providers. We observed that people often face challenges when trying to connect with professionals for various services, such as finding a good quality home improvements product and relible services. Traditional methods of searching through directories or asking for recommendations were time-consuming and lacks transparency.

Our goal is to create a user-friendly mobile app that brings together customers and service providers seamlessly and with the help of smart analytics and data. By leveraging the power of technology, we aim to provide a one-stop solution where customers can easily find, request quotes from, and hire trustworthy professionals for today's and future projects. For service providers, our app offers a platform to showcase their skills, market themselves, connect with potential clients, and grow their presence online.

Expected Business Improvement: We anticipate that our mobile app will significantly improve our business in several ways:

1. Increased Customer Reach: The app will expand our reach to a broader customer base, allowing us to connect with individuals seeking a wide range of services. This increased customer reach can lead to higher service bookings and revenue.


2. Efficient Matching: Our app's matching algorithm will efficiently pair customers with the most suitable service providers, improving the chances of successful transactions. This enhances the overall user experience and builds trust in our platform.


3. Streamlined Communication: The app facilitates direct communication between customers and service providers, reducing misunderstandings and delays. This streamlined communication enhances the quality of service and customer satisfaction.

4. Transparency and Reviews: Transparent pricing, user reviews, and ratings within the app foster trust among users. Customers can make informed decisions based on the experiences of others, while service providers can build their reputations.

5. Payment Integration: Our app will offer secure and convenient payment processing, simplifying transactions for both customers and service providers. This contributes to a hassle-free and efficient payment process.

6. Data-Driven Insights: By collecting data on user behavior and preferences, we can gain valuable insights into market trends, user needs, and areas for app improvement. This data-driven approach allows us to refine our services and adapt to changing customer demands.


# Objective

Creating a mobile app for our service marketplace platform was a strategic decision driven by several compelling reasons. Below, we outline the key motivations behind our choice to develop a mobile app:

1. Enhancing User Accessibility: In today's digital age, mobile devices have become an integral part of people's lives. We recognized the need to meet users where they are, providing a convenient and accessible solution for both customers and service providers. A mobile app allows users to access our platform on-the-go, whether they are at home, at work, or anywhere else, thereby increasing our platform's accessibility.

2. User Experience and Convenience: Mobile apps offer a streamlined and user-friendly experience compared to mobile-responsive websites. By developing a dedicated app, we aim to deliver a smoother, more intuitive, and visually appealing interface. This translates into a more enjoyable experience for users when searching for services, requesting quotes, and communicating with service providers.

3. Utilizing Mobile Device Features: Mobile devices come equipped with various features, such as GPS, push notifications, and in-app messaging, which can be harnessed to enhance the overall user experience. For instance, we can leverage GPS to provide location-based recommendations, send timely notifications about quote responses, and facilitate real-time communication between customers and service providers.

4. Offline Access: Mobile apps can provide limited functionality even when offline, which is especially beneficial in areas with poor or intermittent internet connectivity. This offline access ensures that users can still access critical information and communicate with service providers, even under challenging network conditions.

5. Performance Optimization: Mobile apps are designed to run efficiently on smartphones and tablets, ensuring faster loading times and smoother interactions. This optimized performance contributes to a more responsive and satisfying user experience.

6. Market Competitiveness: In a competitive marketplace, staying ahead of the curve is essential. Many service platforms in the service marketplace industry have already embraced mobile app technology. To remain competitive and provide a comprehensive solution, we decided to develop our own mobile app with new features and ideas.

7. User Engagement and Loyalty: Mobile apps have the potential to foster stronger user engagement and loyalty. They can send personalized recommendations, offer loyalty rewards, and create a sense of community among users. These strategies can lead to increased user retention and long-term customer relationships.

8. Data Collection and Analysis: Mobile apps allow us to gather valuable data on user behavior, preferences, and trends. This data-driven approach empowers us to make informed decisions, refine our services, and continuously improve the user experience.

![Screenshot 2023-09-10 at 10 46 11 PM](https://github.com/shantanuhadap/TBD/assets/60413023/dddf106e-a9aa-4390-beb8-956692af6648.svg)


> The focus is on enhancing the existing service marketplace in an app, either by making improvements to its functionality and user experience, redesigning it for better usability, or creating an entirely new vision that incorporates updated features and technology to better serve local customers and service providers.

# What do you expect this app will do?

> Use Case Title: Requesting Home Flooring Services

> Use Case ID: CUC001

> Primary Actor: Customer


## Preconditions:
•	The customer is logged into the app.
•	The customer's location is known to the app.
•	The customer has specified their project requirements and preferences in the app.
## Postconditions:
•	The customer receives quotes from available service providers.
•	Service providers are notified of the customer's project request.
•	The customer can review and choose few service providers.
## Main Flow:
1.	The customer opens the app and navigates to the "Home Services" section.
2.	The customer selects "Request Service."
3.	The app prompts the customer to confirm their location and provides an option to update it if necessary.
4.	The customer specifies additional details for the flooring service, such as the type of floors (e.g., LVP,  laminate), the number of rooms, preferred service date and time, and any special instructions.
5.	The customer reviews the information provided and submits the estimate request.
6.	The app's matching algorithm identifies available home service providers in the customer's area based on the request details.
7.	The selected service providers receive a notification about the new cleaning request, including the customer's location and requirements.
8.	Service providers interested in the job submit quotes, including their estimated price and availability.
9.	The customer receives notifications as quotes from service providers come in.
10.	The customer reviews the quotes, including service provider profiles, ratings, and reviews.
11.	The customer selects a preferred service provider based on the received quotes and additional information.
12.	The customer contacts the chosen service provider through the app's messaging feature to confirm the booking details and discuss any specifics.
13.	The app sends a confirmation to the customer and service provider, including the agreed-upon date, time, and price for the home cleaning service.
14.	The customer and service provider can communicate further to coordinate any necessary preparations or additional instructions before the scheduled cleaning.
## Alternative Flows:
•	No Available Service Providers: If there are no available service providers for the requested flooring service, the app notifies the customer and suggests alternative service times or asks the customer to consider similar service providers in nearby areas.

•	Customer Cancels Request: If the customer decides to cancel the service request before selecting a service provider, the app updates the request status accordingly and allows the customer to submit a new request.

•	Service Provider Declines Request: If a service provider declines the cleaning request, the app continues to search for alternative providers and notifies the customer of the declined offer.


****************************************************************
****************************************************************


> Use Case Title: Responding to Customer Quote Request

> Use Case ID: PUC001

> Primary Actor: Service Provider


## Preconditions:
•	The service provider is registered and logged into the app.
•	The service provider's availability, service offerings, and payment information are up-to-date in the app.
## Postconditions:
•	The service provider's quote is sent to the customer.
•	The service provider is notified of the customer's decision to accept or decline their quote.
## Main Flow:
1.	The service provider opens the app and accesses the dashboard, which displays incoming customer quote requests, sorted by relevance.
2.	The app presents a list of quote requests from customers, including details such as the type of service, the customer's location, and the customer's specific requirements.
3.	The service provider selects a quote request to review in more detail. They can filter or sort requests based on their expertise and availability.
4.	The service provider evaluates the request, considering factors like their availability, expertise, workload, and travel distance.
5.	If the service provider is interested in the request, they click "Respond to Request."
6.	The app prompts the service provider to enter a quote, including their estimated price for the service, any relevant service options (e.g., package choices), and any special notes or terms.
7.	The service provider reviews the quote information for accuracy and completeness and ensures that it aligns with the customer's specific needs.
8.	After ensuring the quote is accurate, the service provider submits it to the customer for review.
9.	The app confirms the submission of the quote and updates the request status to "Quote Submitted."
10.	The customer receives a notification that a quote from the service provider is available for their review.
## Alternative Flows:
•	Service Provider Declines Request: If the service provider decides not to respond to a quote request, they can choose to decline it. The app updates the request status accordingly and removes it from the service provider's active requests.
•	Customer Accepts Quote: If the customer accepts the service provider's quote, the app notifies the service provider of the acceptance and provides the customer's contact information.
•	Customer Declines Quote: If the customer declines the service provider's quote or chooses another provider, the app notifies the service provider of the customer's decision.
•	Communication with Customer: After the customer accepts a quote, the service provider and customer can communicate further through the app's messaging feature to confirm service details, scheduling, and any specific requirements.
•	Updating Availability: If the service provider's availability changes while a quote is pending, they can update their response accordingly before the customer reviews it.
•	Multiple Quote Requests: Service providers may receive multiple quote requests simultaneously. They can manage and respond to these requests independently, ensuring efficient allocation of their resources.
•	Quote Modification: If the customer requests changes or additional services after the initial quote submission, the service provider can modify the quote accordingly, with clear communication to the customer.
This enhanced service provider's use case provides a more detailed overview of the actions and considerations involved when responding to customer quote requests within the app. It emphasizes the flexibility and adaptability of service providers in managing their responses and optimizing their engagement with potential customers.

***************************

# What is your product vision?

## Product Vision:

For homeowners and property owners who are seeking flooring services and high-quality surfaces products for their projects, "TBD" is a mobile app that will provide a revolutionary features. Unlike current business models or competitors like Thumbtack, Home Advisor, or Angi, our app will go beyond connecting customers with service providers and product suppliers. It will focus on building trust and enduring relationships between customers, remodeling service providers, and surfaces product suppliers, creating a unique ecosystem for home improvement.

Key Features and Advantages:

* Ecosystem: "TBD" will introduce the feature, where customers, remodeling service providers, and surfaces product suppliers can collaborate throughout the remodeling journey. Users will have a unified platform to discuss ideas, share inspiration, and track project progress.

* Project Collaboration Hub: Our app will serve as a central hub where customers can post project details, share design preferences, and set project milestones. Service providers and product suppliers can engage in real-time discussions and offer insights, ensuring everyone is on the same page.

* Personalized Recommendations: "TBD" will use AI and user data to provide personalized recommendations for service providers and surfaces product suppliers based on a customer's project requirements and budget. This tailored approach enhances the matchmaking process.

* Reviews and Testimonials: In addition to traditional reviews, our app will feature collaborative testimonials where customers, service providers, and product suppliers can provide feedback and showcase their positive interactions. This builds trust and fosters strong relationships.

* Resource Library: "TBD" will offer a comprehensive resource library with remodeling tips, product guides, and expert advice. Users can access valuable content to make informed decisions about their projects.

* Community Engagement: To encourage strong relationships, we'll facilitate community engagement through discussion forums, Q&A sessions, and virtual project showcases. Users can connect with like-minded individuals and learn from each other's experiences.

* Streamlined Transactions: While fostering relationships is a priority, we'll also offer a seamless transaction process for hiring service providers and purchasing surfaces products. Users can securely make payments, track orders, and manage project budgets within the app.
