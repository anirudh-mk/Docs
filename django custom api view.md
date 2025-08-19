### API Design: Standardized Responses and Query Helpers

This gist outlines an advanced **`V12APIView`** base class for Django REST Framework (DRF), designed to streamline API development by providing standardized response formats and built-in query helpers for searching and sorting.

-----

### Features

  - **Standardized Responses**: A suite of helper methods (`success_response`, `paginated_response`, `error_response`, `validation_error_response`, `message_response`) ensures consistent and predictable API responses across your application.
  - **Search Functionality**: The `apply_search` method automatically filters a queryset based on a `search` query parameter, using case-insensitive partial matching (`__icontains`) across a configurable list of fields.
  - **Sorting Functionality**: The `apply_sort` method orders the queryset based on a `sort` query parameter. It supports both ascending and descending order and can be configured with a default sort order.
  - **Extensible**: Child classes inherit all these features and can easily customize behavior by overriding class attributes like `search_fields` and `sort_fields`.

-----

### `base.py`

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from django.db.models import Q

class V12APIView(APIView):
    """
    Base API class for version 12 APIs.
    Provides: standardized responses, search, and sorting.
    """

    # 🔹 Override in child views
    search_fields = []
    sort_fields = []
    default_sort = None

    authentication_classes = []
    permission_classes = []

    # ========== Response Helpers ==========
    def success_response(self, data, message="Success", status_code=status.HTTP_200_OK):
        return Response({
            "success": True,
            "message": message,
            "data": data
        }, status=status_code)

    def paginated_response(self, data, total, page, page_size, message="Success"):
        return Response({
            "success": True,
            "message": message,
            "pagination": {
                "total": total,
                "page": page,
                "page_size": page_size
            },
            "data": data
        }, status=status.HTTP_200_OK)

    def error_response(self, errors, message="Error", status_code=status.HTTP_400_BAD_REQUEST):
        return Response({
            "success": False,
            "message": message,
            "errors": errors
        }, status=status_code)

    def validation_error_response(self, errors):
        return self.error_response(errors, message="Validation Error", status_code=status.HTTP_422_UNPROCESSABLE_ENTITY)

    def message_response(self, message, status_code=status.HTTP_200_OK):
        return Response({
            "success": True,
            "message": message
        }, status=status_code)

    # ========== Search & Sort Helpers ==========
    def apply_search(self, queryset):
        search_term = self.request.query_params.get("search")
        if search_term and self.search_fields:
            query = Q()
            for field in self.search_fields:
                query |= Q(**{f"{field}__icontains": search_term})
            queryset = queryset.filter(query)
        return queryset

    def apply_sort(self, queryset):
        sort_field = self.request.query_params.get("sort")
        if sort_field:
            if sort_field.lstrip("-") in self.sort_fields:
                return queryset.order_by(sort_field)
        elif self.default_sort:
            return queryset.order_by(self.default_sort)
        return queryset
```

-----

### `views.py` (Example Usage)

```python
from .base import V12APIView
from .models import Product
from .serializers import ProductSerializer
from rest_framework import status

class ProductListAPIView(V12APIView):
    """
    API view for listing and searching products.
    """
    search_fields = ["name", "category__name"]
    sort_fields = ["name", "price", "created_at"]
    default_sort = "-created_at"

    def get(self, request, *args, **kwargs):
        queryset = Product.objects.all()

        # Apply search and sort using the base class helpers
        queryset = self.apply_search(queryset)
        queryset = self.apply_sort(queryset)

        serializer = ProductSerializer(queryset, many=True)

        # Use the standardized success response
        return self.success_response(serializer.data)

class ProductCreateAPIView(V12APIView):
    """
    API view for creating products.
    """
    def post(self, request, *args, **kwargs):
        name = request.data.get("name")
        if not name:
            # Use the standardized validation error response
            return self.validation_error_response({"name": ["This field is required."]})
        
        # Normally, you would save the product here
        # Product.objects.create(name=name, ...)

        # Use the standardized message response
        return self.message_response(f"Product '{name}' created successfully.", status_code=status.HTTP_201_CREATED)
```

-----

### Example API Responses

#### Success Response

```json
{
  "success": true,
  "message": "Success",
  "data": [
    {"id": 1, "name": "Laptop", "price": 1000}
  ]
}
```

#### Message Response

```json
{
  "success": true,
  "message": "Product 'Laptop' created successfully."
}
```

#### Validation Error Response

```json
{
  "success": false,
  "message": "Validation Error",
  "errors": {
    "name": ["This field is required."]
  }
}
```

#### Paginated Response

```json
{
  "success": true,
  "message": "Success",
  "pagination": {
    "total": 50,
    "page": 2,
    "page_size": 10
  },
  "data": [
    {"id": 11, "name": "Laptop X", "price": 1200}
  ]
}
```
