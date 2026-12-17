import 'package:flutter/material.dart';

void main() {
  runApp(const CommunityHubApp());
}

// 1. Application Structure: MaterialApp
class CommunityHubApp extends StatelessWidget {
  const CommunityHubApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Community Hub',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
        useMaterial3: true,
      ),
      home: const CommunityHubHomeScreen(),
    );
  }
}

// 3 & 8. Listing Model with Null Safety
class Listing {
  final String name;
  final String category;
  final String description;
  final String? phone;
  final String? hours;

  const Listing({
    required this.name,
    required this.category,
    required this.description,
    this.phone,
    this.hours,
  });

  String get phoneText {
    if (phone == null || phone!.trim().isEmpty) {
      return 'Phone not available';
    }
    return phone!.trim();
  }

  String get hoursText {
    if (hours == null || hours!.trim().isEmpty) {
      return 'Hours not specified';
    }
    return hours!.trim();
  }
}

class CommunityHubHomeScreen extends StatelessWidget {
  const CommunityHubHomeScreen({super.key});

  // Sample community business listings (including null optional fields)
  static const List<Listing> _listings = [
    Listing(
      name: 'Savanna Fresh Market',
      category: 'Groceries',
      description:
          'Locally grown produce, fresh herbs, and daily staples sourced directly from neighborhood farmers.',
      phone: '+254 712 345 678',
      hours: 'Mon–Sat: 7:00 AM – 7:00 PM',
    ),
    Listing(
      name: 'Kiboko Corner Bakery',
      category: 'Bakery',
      description:
          'Handcrafted loaves, morning pastries, and custom celebration cakes baked fresh every dawn.',
      phone: null,
      hours: 'Daily: 6:30 AM – 5:00 PM',
    ),
    Listing(
      name: 'Ufundi Tech & Repair',
      category: 'Repair',
      description:
          'Affordable phone screen replacements, diagnostics, and everyday electronics servicing for the community.',
      phone: '+254 798 112 233',
      hours: null,
    ),
  ];

  // 6. Category-specific icons
  IconData _categoryIcon(String category) {
    switch (category.toLowerCase()) {
      case 'groceries':
        return Icons.storefront;
      case 'bakery':
        return Icons.bakery_dining;
      case 'repair':
        return Icons.build_circle;
      default:
        return Icons.business;
    }
  }

  // 7. Reusable component for the screen header
  Widget _buildScreenHeader(BuildContext context) {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: Theme.of(context).colorScheme.primaryContainer,
        borderRadius: BorderRadius.circular(14),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            'Community Hub',
            style: Theme.of(context).textTheme.headlineSmall?.copyWith(
                  fontWeight: FontWeight.bold,
                  color: Theme.of(context).colorScheme.onPrimaryContainer,
                ),
          ),
          const SizedBox(height: 6),
          Text(
            'Discover local shops, makers, and trusted neighborhood services all in one place.',
            style: Theme.of(context).textTheme.bodyMedium?.copyWith(
                  color: Theme.of(context).colorScheme.onPrimaryContainer,
                ),
          ),
        ],
      ),
    );
  }

  // 7. Reusable component for each business listing card
  Widget _buildListingCard(BuildContext context, Listing listing) {
    final colorScheme = Theme.of(context).colorScheme;

    return Container(
      margin: const EdgeInsets.only(bottom: 12),
      padding: const EdgeInsets.all(14),
      decoration: BoxDecoration(
        color: colorScheme.surface,
        borderRadius: BorderRadius.circular(14),
        border: Border.all(color: colorScheme.outlineVariant),
        boxShadow: [
          BoxShadow(
            color: Colors.black.withValues(alpha: 0.04),
            blurRadius: 6,
            offset: const Offset(0, 2),
          ),
        ],
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              Container(
                padding: const EdgeInsets.all(10),
                decoration: BoxDecoration(
                  color: colorScheme.secondaryContainer,
                  borderRadius: BorderRadius.circular(10),
                ),
                child: Icon(
                  _categoryIcon(listing.category),
                  color: colorScheme.onSecondaryContainer,
                  size: 24,
                ),
              ),
              const SizedBox(width: 12),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      listing.name,
                      style: Theme.of(context).textTheme.titleMedium?.copyWith(
                            fontWeight: FontWeight.bold,
                          ),
                    ),
                    const SizedBox(height: 2),
                    Text(
                      listing.category,
                      style: Theme.of(context).textTheme.labelMedium?.copyWith(
                            color: colorScheme.primary,
                            fontWeight: FontWeight.w600,
                          ),
                    ),
                  ],
                ),
              ),
            ],
          ),
          const SizedBox(height: 10),
          Text(
            listing.description,
            style: Theme.of(context).textTheme.bodyMedium,
          ),
          const SizedBox(height: 12),
          Row(
            children: [
              Icon(Icons.schedule, size: 16, color: colorScheme.onSurfaceVariant),
              const SizedBox(width: 6),
              Expanded(
                child: Text(
                  listing.hoursText,
                  style: Theme.of(context).textTheme.bodySmall?.copyWith(
                        color: colorScheme.onSurfaceVariant,
                      ),
                ),
              ),
            ],
          ),
          const SizedBox(height: 6),
          Row(
            children: [
              Icon(Icons.phone, size: 16, color: colorScheme.onSurfaceVariant),
              const SizedBox(width: 6),
              Expanded(
                child: Text(
                  listing.phoneText,
                  style: Theme.of(context).textTheme.bodySmall?.copyWith(
                        color: colorScheme.onSurfaceVariant,
# Community Hub

## Project Description
Community Hub is a Flutter mobile application designed to showcase local businesses, shops, and neighborhood services on a clean, readable home screen.

## Flutter Concepts Used
- `MaterialApp` and `Scaffold` for app-level theming and screen structure
- `Row`, `Column`, `Container`, `Expanded`, and `SizedBox` for layout, alignment, and spacing
- Custom `Listing` data class with null-safe optional properties (`String?`) and fallback getters
- Category-specific Material icons (`Icons`)
- Reusable helper methods (`_buildScreenHeader` and `_buildListingCard`) to avoid repetitive UI code

## Screenshots
Add screenshots of your running Community Hub home screen here (for example, `screenshots/home_screen.png`).

## Challenges Encountered
- Preventing long descriptions or labels inside horizontal `Row` layouts from overflowing on narrower screens by wrapping flexible text in `Expanded`.
- Handling missing (`null`) contact details and operating hours cleanly without null-assertion crashes.

## Lessons Learned
- Breaking UI sections into reusable widget builders makes screens easier to maintain and update with Hot Reload (`r`).
- Null-aware checks and fallback text getters keep cards consistent even when optional business data is incomplete.                        
