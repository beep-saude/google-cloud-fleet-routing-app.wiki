```ruby
require 'rest_client'
# DOCS: https://cloud.google.com/optimization/docs/reference/rest/v1/projects/optimizeTours

authorizer = Google::Auth::ServiceAccountCredentials.make_creds(
  json_key_io: File.open("#{Rails.public_path}/../../optimization_api_service_account.json"),
  scope: 'https://www.googleapis.com/auth/cloud-platform'
)
access_token = authorizer.fetch_access_token!["access_token"]
api_url = 'https://cloudoptimization.googleapis.com/v1/projects/beep-dr:optimizeTours'

start_date = (Time.zone.today + 1.day).beginning_of_day
end_date = (Time.zone.today + 1.day).end_of_day

model_params = {
  globalStartTime: start_date,
  globalEndTime: end_date,
  shipments: [],
  vehicles: []
}

hub_id = 1
hub = DistributionCenter.find_by_distribution_center_obj_id(hub_id)
hub_location = hub.location

calls = Call.includes(route: [:patient_location])
        .joins(call_product: :schedule_slot)
        .joins('INNER JOIN call_products ON call_products.order_ticket = calls.id::text')
        .joins('INNER JOIN suppliers ON suppliers.id = call_products.supplier_id')
        .where(status: 'en_route')
        .where('slot_date >= ?', start_date)
        .where('slot_date <= ?', end_date)
        .where("suppliers.region_obj_id IN(#{hub.region_obj_ids.join(',')})");0

calls.each do |c|
  coordinates = c.request_coordinates

  model_params[:shipments] << {
    label: "Agendamento ##{c.id}",
    shipmentType: c.is_vaccine? ? "Vacinas" : "Laboratório",
    pickups: [],
    deliveries: [
      {
        arrivalLocation: {
          latitude: coordinates.first,
          longitude: coordinates.last
        },
        timeWindows: [
          {
            startTime: c.schedule_date,
            endTime: c.schedule_date + 30.minutes
          }
        ],
        duration: "1500s"
      }
    ],
    loadDemands: {
      weight: {
        amount: "0"
      }
    }
  }
end;0

vehicles_count = (200 / 8).ceil
(0...vehicles_count).each_with_index do |vehicle, vindex|
  model_params[:vehicles] << {
    label: "Técnica ##{vindex + 1}",
    loadLimits: {
      weight: {
        maxLoad: "500000"
      }
    },
    endLocation: {
      latitude: hub_location.first,
      longitude: hub_location.last
    },
    startLocation: {
      latitude: hub_location.first,
      longitude: hub_location.last
    },
    costPerTraveledHour: "3600"
  }
end;0

request_params = {
  parent: 'projects/beep-dr',
  timeout: '300s',
  model: model_params
};0

File.write('/tmp/route_model_2024_04_17.json', request_params.to_json)
File.delete('/tmp/route_model_2024_04_17.json')

request_headers = {
  'Authorization': "Bearer #{access_token}",
  'Content-Type': 'application/json'
};0

puts Benchmark.measure {
  begin
    request = RestClient.post(api_url, request_params.to_json, request_headers)
    response_json = JSON.parse(request.body)
    File.write('/tmp/routes_vac_sao_cristao_2024_04_12.json', response_json)
    puts "Quantidade de rotas: #{response_json["routes"].count}"
    puts "Arquivo salvo"
  rescue RestClient::Exception => e
    puts e.response.body
  end;0
}```