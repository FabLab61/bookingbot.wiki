# General guidelines

https://metacpan.org/pod/distribution/perl/pod/perlstyle.pod

https://metacpan.org/pod/distribution/Perl-Tidy/bin/perltidy

https://metacpan.org/pod/distribution/perl/pod/perlootut.pod

https://metacpan.org/pod/distribution/perl/pod/perlobj.pod

# Particular guidelines

It's good idea to always pass arguments to new class or function as named hashes if arguments > 2.
Named params are always better

So don't do like this (_InstructorFSMController.pm_)

```perl
sub new {
	my ($class, $user,
		$chat_id, $api,
		$instructors, $resources, $recordtimeparser) = @_;

	my $self = $class->SUPER::new($chat_id, $api); # init instance of parent class (BaseFSMController)
	$self->{instructor} = $instructors->name($user->{id});
	$self->{resources} = $resources;
	$self->{recordtimeparser} = $recordtimeparser;
	$self->{log} = Log->new("instructorfsmcontroller");

	$self;
}
```


So call of this method will be (_FSMFactory.pm_)

```perl
InstructorFSMController->new(
			$user,
			$chat_id,
			$self->{api},
			$self->{instructors},
			$self->{resources},
			$self->{recordtimeparser}));
}
```

When following style guide

```perl
sub new {
	my ($class, $params) = @_; # $params - hash with named parameters
	my $self = $class->SUPER::new($params->{chat_id}, $params->{api}); # init instance of parent class (BaseFSMController)
	$self->{instructor} = ($params->{instructors})->name($params->{user}{id});
	$self;
}

has recources;
has recordtimeparser;
has log => Log->new("instructorfsmcontroller");

# ...

InstructorFSMController->new(
	user => $user,
	chat_id => $chat_id,
	api => $self->{api},
	instructors => $self->{instructors},
	resources => $self->{resources},
	recordtimeparser => $self->{recordtimeparser}
);
```