platform :ios, '15.0'

target 'TetrisDiffingCompetition' do
  use_frameworks!

  pod 'DifferenceKit'
  pod 'Differ'
  pod 'Dwifft'
end

# Let the pods inherit the platform version above; their own minimums are too old for current Xcode.
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings.delete 'IPHONEOS_DEPLOYMENT_TARGET'
    end
  end
end
