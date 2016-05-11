Follow HTTP traffic

    % sudo tshark -i en5 -Y 'http.request.method == "GET"' "port 80"

